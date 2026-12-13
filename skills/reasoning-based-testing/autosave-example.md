# Fictional Example: Out-of-Order Autosaves

This example shows how to separate the expected behavior from a possible
finding. The editor and code below are invented. Keep the analysis out of
the first-pass brief.

## Expected cases

A text editor numbers each revision of a document in increasing order. Each
save job carries a complete snapshot. Jobs may finish in any order and a
failed acknowledgement can cause a retry. Reopening the document must show
the highest revision successfully saved, even after a restart.

Start each case with a blank document at revision 0. Type `A` (revision 1),
then append `B` (revision 2). Each edit queues its own save job.

| Case | Order of events | Expected result on reopen |
|---|---|---|
| A | Save 1, then save 2 | Revision 2, `AB` |
| B | Save 2, then deliver the delayed job for 1 | Revision 2, `AB` |
| C | Save 1, lose its acknowledgement, save 2, restart and retry 1 | Revision 2, `AB` |

Pass the cases, relevant source snapshot and neutral entry points to the
reasoner. Keep previous findings and test results separate.

## Illustrative analysis

Suppose the snapshot contains this simplified implementation.

```text
onEdit(document):
    queue.enqueue(snapshot(document))

onSave(job):
    storage.replace(job.documentId, job.revision, job.text)

onOpen(id):
    return storage.read(id)
```

Trace the queue and storage implementations before drawing a conclusion.
If the queue can deliver jobs out of order and `replace` unconditionally
overwrites the stored revision, case A works but B exposes a defect. The
last job writes revision 1, so reopening shows `A` and loses the second edit.
Case C also depends on whether the queue retains unacknowledged jobs across
a restart. Without that evidence, leave C unconfirmed.

To check B at runtime, hold the first job, let the second finish, then release
the first and reopen from storage. Assert both revision and text. A green
check of the open editor's in-memory text alone would miss the stale write.
