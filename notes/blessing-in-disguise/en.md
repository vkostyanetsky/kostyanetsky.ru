---
title: A Blessing in Disguise
description: How DeleteVersions() led us to a race condition in the code that enables data history.
created: 2026-12-19 23:54:17
tags:
- 1c
- work
options:
---

Oh, right. In [my last post](/notes/reordered-uuid), I promised you a story about Fresh. A while back, we were rolling out a new release across our Fresh application farm. In that release, we’d finally split up our old settlement document type. It was a beast — unwieldy, convoluted, and occasionally downright baffling. We’d taken all the operations it handled and divided them between two <s>BIG, BEAUTIFUL</s> simpler document types.

Getting the conversion right took some doing. For one thing, we wanted customers to be able to look up who changed what in the old documents and when, even after the upgrade. The new document types had very little metadata in common with the old one, but that didn’t matter much for our purposes.

In short, we had to migrate the data history. Easy enough on its own.

- When we save a new document, the platform automatically creates its first version.
- We delete that version, then write all the versions of the old document, one by one.

Something like this:

```
BeginTransaction();

Try

	DataHistory.DeleteVersions(FirstDocumentRef);

	For Each VersionRow In Versions Do
		DataHistory.WriteVersion(...);
	EndDo;

	CommitTransaction();

Except
	...
EndTry;    
```

## The Problem

On a few of our Fresh instances, the upgrade started failing at `WriteVersion()`. The error was a nasty one, and all too familiar.

```
Error calling context method (WriteVersion)
...
Errors occurred earlier in this transaction!
```

The upgrade failed in some data areas, and even there, only for certain document types. I couldn’t reproduce it locally. On Fresh, though, every time we tried to upgrade an instance, it blew up again. In different areas each time.

Wondering what the hell was going on? So was I.

## Who Killed the Transaction?

It didn’t take long to come up with a few theories. Maybe the DBMS had returned an error and the platform had quietly swallowed it? Or maybe an `UpdateHistory()` call was running in parallel and had thrown a wrench in the works? Come to think of it, we’d also tweaked the indexes on the data history tables by hand a while back. Had that come back to bite us?

No point guessing, so I went straight to the technological log (`SDBL`, `DBMSSQL`, `EXCP`). Here’s the abridged version.

```
SDBL     Func=BeginTransaction                                  ← BeginTransaction();
DBMSSQL  SELECT ... FROM _DataHistoryLatestVersions1 ... Rows=0 ← DeleteVersions()
SDBL     Func=setRollbackOnly                                   ← DeleteVersions()
EXCP     Errors occurred earlier in this transaction!           ← WriteVersion()
```

So `DeleteVersions()` looks for versions of the document, finds none (`Rows=0`), and… quietly marks the transaction for rollback (`setRollbackOnly`). No exceptions. As far as the platform’s concerned, everything’s peachy. Then the very next call to the database — `WriteVersion()` in our case — blows up.

(I mean, someone asks you to delete something. Nothing to delete? Then just commit anyway. It’s practically free! But no, as usual, the platform has its own very special way of doing things.)

Looks like all we need to do is move `DeleteVersions()` outside the transaction and we’re golden. Then an unpleasant thought struck me. What do you mean, the document has *no versions*? We’ve got data history enabled for it, and we’ve just created it. There has to be at least one.

## Schrödinger’s Data History

I logged into one of the affected areas and, just for my own peace of mind, checked that `DataHistory.GetSettings()` returned `Use = True`. So far, so good. I took one of the documents the conversion had created and saved it again. Sure enough, no history. Once again, no errors, but saving the document didn’t create a version. I called `UpdateHistory()` manually. Still nothing.

Now *that* was a bit more serious. I ventured into the inner sanctum (the DBMS, I mean), and things cleared up pretty quickly.

As a reminder, the platform stores data history settings in `_DataHistorySettings` and snapshots of each object’s metadata in `_DataHistoryMetadata`. Our document type had a settings row in the first table, but I couldn’t find a single matching snapshot in the second. So the platform quietly drops every entry for that document type from the data history queue. Again, no exceptions. It just loses the very data it’s supposed to save.

![Wolf](wolf.gif)

(Honestly, I’m speechless. How does this even happen? Are there bonobos secretly working at 1C on Dmitrovskoye Highway, three to a trench coat? Is that where all this stuff comes from?)

I checked the other objects and areas where the upgrade had failed. Same story everywhere.

## The Fourth Horseman

So what went wrong with the data history settings? I’ll spare you the detective work (this post’s getting long enough as it is) and cut to the chase.

Almost all the affected document types were new in this release.

Here’s how we enable data history for new objects. Each area has its own history settings. Before running the upgrade handlers, ERP goes through all the metadata objects and checks which ones don’t have settings yet in that area. For those objects, ERP calls `DataHistory.SetSettings()` to enable history, then writes the initial versions.

Fresh uses background jobs to upgrade data areas in parallel, say five to ten areas at a time. A brand-new object won’t have settings anywhere yet. So when an upgrade kicks off, several areas start enabling history for the same object at pretty much the same time. What happens if two of them call `SetSettings()` simultaneously for the same document type?

Here’s what happens. On each call, the platform writes to the two tables I mentioned earlier.

- In `_DataHistorySettings`, each area gets its own settings row. No problem there.
- In `_DataHistoryMetadata`, each new snapshot of an object’s metadata gets the next number in the sequence. All areas share this table, and the unique index covers just `_MetadataId` and `_MetadataVersionNumber`.

If both areas work out the next number before either one writes its snapshot, they’ll come up with the same number. Whoever gets their row in first wins. The runner-up gets a “Data uniqueness condition is violated” error. A classic race condition, in other words. One of the Four Horsemen of the Developer Apocalypse (the other three being cache invalidation, naming things, and off-by-one errors).

And I could live with that if the platform threw an exception at this point. But it looks like `SetSettings()` simply isn’t atomic. The changes to `_DataHistorySettings` stick even if the update to `_DataHistoryMetadata` fails. As far as the platform’s concerned, data history is now enabled for the object. In practice, it won’t record a thing.

## One at a Time, Please!

To avoid the race, we can get the areas to line up. That way, they’ll take turns calling `SetSettings()`.

The simplest way to do that is with an exclusive managed lock. Let’s use the `SubsystemVersions` information register, for example.

```
BeginTransaction();

Try

	DataLock = New DataLock;
	LockItem = DataLock.Add("InformationRegister.SubsystemVersions");
	LockItem.SetValue("SubsystemName", "AuditLogServer.DataHistorySettings");
	LockItem.Mode = DataLockMode.Exclusive;
	DataLock.Lock();

	DataHistory.SetSettings(MetadataObject, Settings);

	CommitTransaction();

Except

	RollbackTransaction();
	Raise;

EndTry;
```

Why this register? It isn’t partitioned by data area, so all areas share the same lock. While one area writes its settings, the others wait. We don’t even need a record with that `SubsystemName` in the register. We can lock the key value itself.

## Thanks?

Honestly, if `DeleteVersions()` hadn’t started killing the conversion with that stupid rollback, we’d probably never have stumbled across this delightful collection of design decisions by the platform developers. In some areas, the platform wouldn’t have recorded a single change to documents of the new types, and we’d have been none the wiser. Some areas would also have lost the entire history of the original settlement documents. So… thanks, platform developers, I guess?

Anyway, that was a fun one to track down. I enjoyed poking around, uh, under the hood.

(I think I’d have made a pretty good proctologist. Somewhere along the way, I just took a wrong turn.)