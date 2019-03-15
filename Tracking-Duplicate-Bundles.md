# Tracking Duplicate Bundles


This guide is based on the procedures used to [track the missing bundles for the Tabula Muris (TM) dataset in production](https://github.com/HumanCellAtlas/ingest-central/issues/343). Other datasets might have slightly different structures, some of the points here might not apply. However, the hope is that the general guidelines remain useful.

## Overview

* Verifying discrepancies between bundle manifest and error logs
* Determining candidate bundles
* Extracting candidate assaying processes
* Compiling data

## Verifying Discrepancies

For TM dataset, there are a total of 99,840 bundles expected but only 99,495 were successfully exported to the Data Store. The logs indicate a total of 349 failed exports, which did not add up exactly with was reported in the bundle manifests. To see if any of those reported failures were somehow false negatives, the reported processes needed to be cross checked with the bundle manifest. Since the bundle manifests only contain the process UUIDs, a list of UUIDs were retrieved by using the list of process id's extracted from the logs.

```
for process_id in $(cat process_ids.lst); do \
curl -s https://api.ingest.data.humancellatlas.org/processes/${process_id} | \
jq '.uuid.uuid' | sed 's/"//g"' > process_uuids.lst
```

---
**Legacy UUID Subtype**

Alternatively, the UUIDs could have been retrieved directly from the MongoDB database, and this was actually the original approach. However, at the time, UUIDs stored in the database use the legacy 0x03 `BinData` format that made it difficult--almost impossible--to retrieve the UUIDs in proper format. Bundle manifests are created using a different encoding for the UUIDs, and they don't directly link back to the metadata; they only record the string representations of the UUIDs.

---

With a list of process UUIDs, the manifests can be checked for any bundles that contain any of the processes that were reported to have failed. *Note that this only works under the assumption that bundles can only contain exactly one sequencing process*. With MongoDB running the Kubernetes cluster as `mongo-0`, the check can be done like:

```
for process_uuid in $(cat process_uuids.lst); do \
kubectl exec -it mongo-0 -- bash -c "mongo admin --quiet --eval \
'db.bundleManifest.findOne({\
  envelopeUuid: \"${REPLACE_WITH_ENVELOPE_UUID}\", \
  \"fileProcessMap.${process_uuid}\": {\$exists: true}\
})'"; done | grep -vE '^null.*$'
```

---

**Evaluating MongoDB Query with Local Shell Variables**

Notice in the query above that instead of directly invoking `mongo` on the `mongo-0` pod, it is passed as command line argument to `bash`. This is made to be able to supply local shell variables to the MongoDB query.

---


If the command above returns a non-null database object, it means one of processes matched a bundle manifest, which means it's been exported successfully. However, in the case of TM, there was none, and so the conclusion was that all processes that were reported to have failed exporting actually failed. The only other possibility is for 4 out of the 99,495 bundles that were successfully exported to be duplicates.
