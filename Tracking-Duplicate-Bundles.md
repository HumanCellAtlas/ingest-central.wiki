# Tracking Duplicate Bundles
---

This guide is based on the procedures used to [track the missing bundles for the Tabula Muris (TM) dataset in production](https://github.com/HumanCellAtlas/ingest-central/issues/343). Other datasets might have slightly different structures, some of the points here might not apply. However, the hope is that the general guidelines remain useful.

## Overview

* Verifying discrepancies between bundle manifest and error logs
* Determining candidate bundles
* Extracting candidate assaying processes
* Compiling data

## Verifying Discrepancies

For TM dataset, there are a total of 99,840 bundles expected but only 99,495 were successfully exported to the Data Store. The logs indicate a total of 349 failed exports, which did not add up exactly with was reported in the bundle manifests. To check if any of those reported failures were somehow false negatives, the reported processes neeed to be cross checked with the bundle manifest. 
