# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->61.1<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.011<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->3.6<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->15<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
The local word count was the fastest (0.011 s), followed by Spark TF-IDF (3.6 s) and cloud MapReduce (61.1 s). The local and cloud word counts are directly comparable because they perform the same computation. The cloud job also spends time on function startup, HTTP requests, workflow scheduling, Cloud Storage operations and retries. Spark performs a heavier computation with two reduceByKey operations and a join, but runs on one machine. Its shorter runtime suggests that distributed orchestration and communication dominate the cloud job for this small corpus.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
The four stages contain three shuffles, caused by the two reduceByKey operations and the join. I observed 15 retries for 16 original tasks, a retry-to-task ratio of about 94%. Including retries, an estimated 15 of 31 attempts failed, or 48%. This exceeds the configured 30% failure probability, but random variation is possible in a small experiment.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
flatMap, map, reduceByKey and join are transformations. flatMap emits term-document pairs, map changes their representation, reduceByKey aggregates counts, and join combines TF and DF. The final map calculates TF-IDF. parallelize creates the initial RDD. build_tfidf_rdd builds the lineage lazily, and toDebugString displays it without executing the computation. collect is the action that triggers execution and returns the results to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
Spark can reconstruct the lost partition using its RDD lineage. Recovery starts at the first shuffle boundary, ShuffledRDD[3], between stages 0 and 1. If the shuffle files are still available, Spark can reuse them to recompute the missing partition. Otherwise, it reruns the necessary upstream tasks while reusing surviving shuffle outputs.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows (mr-wordcount, defined in workflow.yaml).<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->Cloud Run function mr-worker, implemented in main.py.<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Google Cloud Storage, holding input splits, shuffle files and reducer outputs.<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->The partition(word, num_reducers) function in mapreduce.py.<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
The barrier is provided implicitly by the parallel-for construct in map_phase. Cloud Workflows waits until every map branch completes successfully before proceeding to reduce_phase, ensuring all shuffle files are available.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
The worker is stateless and writes deterministic results to fixed Cloud Storage object paths. Repeating a task overwrites the same files with identical data, making retries safe even if a previous attempt already wrote its output. If run_map appended pairs instead, repeated execution could duplicate intermediate records. Reducers would count those duplicates and produce incorrect word frequencies.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
With chaos 0.3, I observed failed map calls followed by successful retries in the Workflows execution view. Logs Explorer recorded 15 HTTP 503 responses from mr-worker. Despite these failures, all 12 map tasks and 4 reduce tasks completed successfully. The job finished in 61.1 seconds, and the final word count was identical to the local reference.
<!--/answer-->