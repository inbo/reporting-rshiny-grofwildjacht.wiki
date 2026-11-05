1. Check the [deployment_uat](https://github.com/inbo/reporting-rshiny-grofwildjacht/actions/workflows/deployment_uat.yml) action to verify whether the most recent commit of this PR has been deployed to the UAT.
2. Open [faunabeheer-uat.inbo.be](https://faunabeheer-uat.inbo.be/) and test the proposed changes thoroughly, paying close attention to any unwanted side effects.
3. Open [wbe-uat.inbo.be](https://wbe-uat.inbo.be/) and test the proposed changes thoroughly, paying close attention to any unwanted side effects.
4. If any issues arise, list them in a "Request Changes" review, categorizing them using the scale below:

 **Severity:**
 * ♦️ **Breaking issue:** The app fails to start, causes a timeout, a new graph is completely incorrect, or a proposed change is missing. These issues **must be fixed** before merging.
 * 🟠 **Notable issue:** The app fails in a specific rare case, an existing graph contains an error, or a proposed change is only partially fixed/creates an unexpected but non-breaking effect. These issues should ideally be fixed before merging; however, they can be postponed to a future release if necessary.
 * 🟡 **Nice-to-have:** A new feature, a small aesthetic tweak, or an unrequested tweak. These should only be addressed if they offer a high reward for low effort, or if no other issues exist and there is ample development time left.


 **Actionability:**
 * 👋 **We'll fix this:** Data issues, text issues, or small, easy app issues that we can fix ourselves.
 * 👉 **Can you fix this?:** More complex app issues that are most efficiently fixed by the external developer.
 * 🤝 **We need to work together on this:** Complex issues arising from a combination of data and app problems that require collaboration to resolve.


 **Example formatting for an issue report:**
 > * ♦️ 👉 The age distribution graph fails to load and causes the app to crash when selecting the 2023 season.
 > * 🟠 🤝 Filtering the harvest data by the "unknown" region shows incorrect totals; the database query might need adjusting alongside the UI.
 > * 🟡 👋 The y-axis label on the weight chart is misspelled as "Weigth".

5. Repeat steps 1–4 until all breaking and most notable issues are fixed.
6. Approve the PR.
7. Merge the PR.
8. Wait for the [deployment_uat](https://github.com/inbo/reporting-rshiny-grofwildjacht/actions/workflows/deployment_uat.yml) github action to complete
9. Open [faunabeheer-uat.inbo.be](https://faunabeheer-uat.inbo.be/) and check whether the proposed changes came through
10. Open [wbe-uat.inbo.be](https://wbe-uat.inbo.be/) and check whether the proposed changes came through

***
 ### if a breaking or multiple notable issues are detected (and listed as issues) postpone the next steps until these are fixed => repeat 1 - 10

***

11. create a release
12. wait for the [deployment_prod](https://github.com/inbo/reporting-rshiny-grofwildjacht/actions/workflows/deployment_prod.yml) github action to complete
13. Open [faunabeheer.inbo.be](https://faunabeheer.inbo.be/) and check whether the proposed changes came through
14. Open [wbe.inbo.be](https://wbe.inbo.be/) and check whether the proposed changes came through

