## **Need for Review flow**

Currently with the Annotation flow, the quality check component is missing. The introduction of the review workflow ensures the Maker-Checker principle is strictly followed in Anudesh.

In Anudesh, the data to be annotated are classified as tasks, with the users submitting annotations for each task. With the introduction of the review feature, a task is submitted for review by the annotator and the correct annotation of a task is finalized only after a check by the reviewer.

## **Review Guidelines**

This review feature is to improve the overall quality of the prompts submitted as part of each project. While prompts can be a subjective matter that would depend on the creativity of the annotator, a reviewer should look at it from the requirement perspective as a second opinion to ensure that the prompts align with the given instructions.

The main points the reviewer would look for are:

* Does the prompt align with the given intent?
* Does the prompt align with the given domain?
* Does the prompt align with the specified language requirement?
* Is the prompt set in the Indian context?

If all of the above requirements are met, the reviewer would mark it as ‘Accepted’.

If there are significant mismatches in the prompt with the instruction, the reviewer would add remarks in the notes section and mark the task as ‘To Be Revised’. Any task marked as 'To Be Revised' by the reviewer, will be sent back to the annotator for revision. The annotator would then make the necessary corrections and resubmit it to be reviewed by the reviewer for a second time. 

If the errors are minor the reviewer may edit and then mark the task as ‘Accepted with Minor Changes’.

If the errors are major, the reviewer may edit and then mark the task as ‘Accepted with Major Changes’.

Reviewers are oriented to begin with so that they are aware of the guidelines to follow when reviewing tasks. 

## **Introduction of new status**



Review

Unreviewed - Initially a labeled task which is yet to be reviewed by the reviewer is present under 'Unreviewed' status
Accepted - If the reviewer of a ‘labeled’ task is good with the output, the task can be moved to ‘Accepted’
Accepted with Minor Changes - If the reviewer makes minor changes to the ‘labeled’ task and accepts, the task moves to ‘Accepted with Minor Changes’ status.
Accepted with Major Changes - If the reviewer makes major changes to the ‘labeled’ task and accepts, the task moves to ‘Accepted with Major Changes’ status.
To Be Revised - If the reviewer is not satisfied with the output of a ‘labeled’ task, it can be ‘rejected’ and this task goes back to the annotation workflow.
Skipped - A reviewer can skip a task and mark it as 'Skipped'
Draft - A reviewer can save a task under 'Draft' status and edit and submit it later.