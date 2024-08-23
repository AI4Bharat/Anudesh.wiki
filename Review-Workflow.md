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

If there are significant mismatches in the prompt with the instruction, the reviewer would add remarks in the 'review notes' section and mark the task as ‘To Be Revised’. Any task marked as 'To Be Revised' by the reviewer, will be sent back to the annotator for revision. The annotator would then make the necessary corrections and resubmit it to be reviewed by the reviewer for a second time. 

If the errors are minor the reviewer may edit and then mark the task as ‘Accepted with Minor Changes’.

If the errors are major, the reviewer may edit and then mark the task as ‘Accepted with Major Changes’.

Reviewers are oriented to begin with so that they are aware of the guidelines to follow when reviewing tasks. 

## **Introduction of new status**

### Annotation

* Unlabeled - Initial status of a task
* Skipped - When a task is not annotated and instead skipped, its status changes to ‘Skipped’.
* Draft - When a task requires some discussion later and Annotator wants to come back to a task later, such tasks can be marked as “Draft”
* Labeled - Upon submission of annotation by the annotator, it changes to ‘Labeled’
* To Be Revised - When a reviewer sends a task back to the annotator for correction, its status is marked as 'To Be Revised'. When the annotator submits a 'To Be Revised' task, its status changes to 'Labeled'.

### **Review**

* Unreviewed - Initially a labeled task which is yet to be reviewed by the reviewer is present under 'Unreviewed' status
* Accepted - If the reviewer of a ‘labeled’ task is content with the output, the task can be moved to ‘Accepted’
* Accepted with Minor Changes - If the reviewer makes minor changes to the ‘labeled’ task and accepts, the task moves to ‘Accepted with Minor Changes’ status.
* Accepted with Major Changes - If the reviewer makes major changes to the ‘labeled’ task and accepts, the task moves to ‘Accepted with Major Changes’ status.
* To Be Revised - If the reviewer is not satisfied with the output of a ‘labeled’ task, it can be ‘rejected’ and this task goes back to the annotation workflow.
* Skipped - A reviewer can skip a task and mark it as 'Skipped'
* Draft - A reviewer can save a task under 'Draft' status and edit and submit it later.

## **Enabling Review for a Project**

The review feature will be kept optional for all projects. It can either be set during project creation or later enabled/disabled after project creation using the project settings page.

Review workflow can be enabled by the Admin only.

The review can be enabled for any project by following the below steps:

* Click on the Projects tab
* Select a specific project card
* Click on Project Settings and navigate to the Advance sub tab.
* The 3rd panel has the toggle option to enable/disable the review for the selected project.

## **Adding Reviewers to a Project**

Any member of a workspace to which the project belongs to, can be added as a reviewer to a project, irrespective of their user role. A project can have multiple reviewers.

The ‘Reviewers’ tab of a project lists all its reviewers. Clicking on the ‘Add Reviewers to Project’ button in the page lists all the members of the project workspace and one can select the members to be added as reviewers. ‘Annotation_reviewers’ field is used for it in the database.

The ‘Members’ tab of a project lists all the annotators of the project. A reviewer can also be added as an annotator to a project.

## **Generating Review Tasks**

When a project does not have review enabled, any task which has been annotated by the required number of annotators for it, will be marked as ‘Accepted’. Only those tasks which are in the ‘Accepted’ status are considered for having their annotation exported to the dataset.

Once review is enabled for a project, if it already has tasks in the ‘Accepted’ status, they are moved to ‘Labeled’ status. If a review-enabled project doesn’t have any task in the ‘Accepted’ status, any new task submitted by the annotator is marked as ‘Labeled’.

These ‘Labeled’ tasks are only sent for review to the reviewers. Any tasks in all other statuses are not considered for review.

## **Task Allocation for Reviewers**

Anudesh follows the same dynamic task allocation mechanism as the Annotation workflow.

A reviewer can review a set of ‘Labeled’ tasks which have not been annotated by them. A reviewer can use the ‘Pull New Batch’ feature under the ‘Review Tasks’ tab to pull a set of tasks to be reviewed, in batches of 5.

A reviewer can pull in a batch of tasks in sets of 5, 10 or 15. At any given point of time, a reviewer can only have a maximum of 60 unreviewed tasks. These are the numbers set by default, but these can be customized too.

## **Deallocating Tasks of a Reviewer**

A reviewer can choose to deallocate the unreviewed, skipped and draft tasks assigned to him by using the ‘Deallocate Tasks’ feature. Any task already reviewed by the reviewer will continue to belong to the reviewer.

## **Review Workflow**

In Annotation Output Versions involving review with the review enabled project, Anudesh retains two versions of annotations: Final version by annotator & Final version by reviewer

A reviewer can either accept an annotation as it is, in which case, the task status will be moved to ‘Accepted’. A reviewer can make changes to an annotator’s annotation and then submit it assigning it an ‘Accepted with Minor Changes’ or 'Accepted with Major Changes' status, as required.

In the case of tasks with multiple annotations (there can be projects which can have more than one annotator annotating the same task), the reviewer can choose the correct annotation and approve it. The task becomes ‘Accepted’.

A reviewer can reject an annotation, in which case the task will be marked as ‘To Be Revised’ and sent back to the reviewer who did the annotation. In the future, some notification mechanism will be implemented to inform an annotator that a task has been sent for revision by the reviewer.

For every task, all annotations done by its annotators (there can be projects which can have more than one annotator annotating the same task) and the annotation of a reviewer are stored. Each annotator or reviewer will have only one version of annotation stored which will be constantly updated with each change made by a user.

A reviewer can add ‘Notes’ to any task using the ‘Review Notes’ feature. For ‘To Be Revised’ tasks, an annotator can see reviewer’s notes. An annotator can also add notes to a task using ‘Annotator Notes’ which can be seen by the reviewer.

For ‘To Be Revised’ tasks, the annotator corrects the annotation and resubmits it. The task status changes to ‘Labeled’. The task comes back to the same reviewer, who can then review it.

A task can go through multiple review cycles before finally transitioning to ‘Accepted’ or ‘Accepted With Minor/Major Changes’ state, exporting Reviewed Tasks to Dataset

All reviewed tasks under ‘Accepted’ or ‘Accepted with Major/Minor Changes’ are considered as ones having final correct annotation and only those are exported to dataset when ‘Export to Dataset’ feature in a project is used.


