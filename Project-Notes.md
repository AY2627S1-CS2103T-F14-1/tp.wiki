Shared notes for team F14-1 (TutorConnect). Newest entries go at the top.

---

## Week 10: v1.3/v1.4 postmortem (23 Oct 2026)

**Attendees:** Benjamin

> Draft prepared by Bryan from what happened during v1.4. Please add your own points and confirm the improvements as a team.

### What worked

- Forking workflow with one issue, one branch and one PR per feature kept changes small and easy to review.
- PRs received reviews with inline comments before merging.
- Each v1.4 issue was assigned a milestone, so progress was easy to track on the dashboard.
- Splitting work into small PRs made changes easy to review and quick to merge.
- Issues, pull requests and milestones gave the team a useful record of delivery work and follow-up changes.

### What didn't work

- **Missed the v1.4 deadline.** The milestone and the v1.4 release were wrapped up on Fri 23 Oct instead of Thu 22 Oct 23:59.
- **Unassigned issue.** #62 (student level and subjects) never had an owner and was moved to v1.5.
- **Inconsistent merging.** One PR (#59) was squash-merged by its author while changes were still requested. The team convention is merge commits after one approval.
- **Merge conflicts late in the iteration.** #63 conflicted with #59 in the User Guide command summary and had to be resolved before merging.
- **No CI on recent PRs.** GitHub Actions did not run, so merges relied on local checks only.
- **Wrong deadline time.** The v1.4 milestone was due 22 Oct 00:00 UTC (08:00 SGT) instead of 23:59 SGT.
- **Hard to see what everyone is working on.** GitHub does not show progress live, so we only saw work once an issue or PR was updated.
- **Overlapping work near the deadline.** When everyone finishes their code at once, GitHub makes it hard to check that two members are not working on the same feature.
- **Release preparation started late.** Final documentation, release checks and milestone wrap-up competed with feature work near the deadline.

### Process improvements for the next iteration

- [ ] Assign every issue when it is created. Check for unassigned issues at each meeting.
- [ ] Set an internal deadline one day before each official deadline, leaving time to merge, close the milestone and release.
- [ ] Merge only after one approval, using a merge commit, and have someone other than the author merge.
- [ ] Merge small PRs early to reduce conflicts in shared files such as the User Guide.
- [ ] Set milestone due dates to 23:59 SGT on the deadline day.
- [ ] Decide who does each release (JAR and release notes) when planning the iteration.
- [ ] Post in the team chat when starting an issue, so everyone knows who is working on what.
- [ ] Open a draft PR early for each issue, so overlapping changes are spotted before the deadline.
- [ ] Use a release checklist and start final verification before the feature deadline, not after it.
