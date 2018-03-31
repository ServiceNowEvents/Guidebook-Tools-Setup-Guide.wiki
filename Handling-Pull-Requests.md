# Handling Pull Requests

**Note** - When working with pull requests on the GitHub site, this really emphasizes the need to sync often when editing local copies of your guidebook. If you need a reminder, see the [bottom of this document](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/wiki/Handling-Pull-Requests#sync-early-and-often).

You may get pull requests submitted against your guidebook.md file as the editing cycle continues. Those are edits that are suggested by someone else, such as writer's from Info Dev who are cleaning up language and enforcing stylistic consistency.

## Viewing the Changes

1. In order to view the changes, first open your repository on the GitHub website. Navigate to that pull request by clicking the Pull Request tab, then clicking on the title of the request.

    ![Navigate to pull request](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/navigate_to_pull_request.png)

1. Click on the Files Changed Tab and then Unified. This will show you the before and after, with the original on the left and the proposed changes on the right.

    ![Change view](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/change_view.png)

## Accepting the Changes

1. If you are good with the changes proposed, then you can accept the changes. To do that, click the "Conversations" tab then enter a commment such as "Accepting copy edits" and click the green "Merge Pull Request" button.

    ![Merge Pull Request](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/merge_pull_request.png)

1. That is all you need to do to to incorporate the suggested changes.

## Rejecting the Changes

1. If you don't agree with some of the edits, then you can request revisions. To do that, click back to the "Files Changed" tab. Click the green "Review Changes" button, which will open up a modal window.

1. In the "Review Summary" check box, explain what you don't agree with. Be sure to select the "Request Changes" option then click the green "Submit Review" button.

    ![Request Changes](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/request_changes.png)

1. After you submit that, you will see the "Changes requested" notification on the pull request.

    ![Changes Requested](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/changes_requested.png)

1. After the editor makes the changes, you will get a notification via email. The update will come in the form of a new pull request. If you look at the new changes and are satisfied, then go first to the original pull request and approve changes, then accept the new changes in the second pull request as outlined in the Accepting the Changes section above.

    ![Approve Changes](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/approve_changes.png)

1. After that, go to the subsequent pull request and merge those changes as well. You want to do them in the order created so that the edits are applied in that order. If in doubt, feel free to reach out and ask for help from the editor.

## Sync Early and Often 

**Note** If these pull requests are open for long enough, administrators may accept them on your behalf. This will not happen if the content is changing, but for minor formatting edits or to fix broken imports this may be the case. It is important that you sync frequently to avoid getting conflicts when you modify files. Any time you return to editing your guidebook, always begin with a sync. 


![Sync from VS Code](https://github.com/ServiceNowEvents/VSCode-Setup-Guide/raw/master/images/sync_vs_code.png)
