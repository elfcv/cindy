# Private Git market on a real isolated Host

- Host `c881dac0f8b080cc161f568e37d217ed43fef4a8`
- iOS `b5199fe986b1b50c7bc615b79770d86cf47a3cf1`, iPhone simulator, iOS 27.2, mock disabled

## A. Install and review

Hello Note and Local Runner each installed once on the isolated Host. Both confirmation sheets showed the computer, private Git source and permission disclosure. Local Runner additionally disclosed bundled Node execution. The Allow button was disabled until Review source and permissions was selected. The confirmation captures below are in dark appearance.

- [Hello Note before review](real-host-b5199fe-a-note-approval-dark.png)
- [Hello Note after review](real-host-b5199fe-a-note-reviewed-dark.png)
- [Local Runner before review](real-host-b5199fe-a-runner-approval-dark.png)

## B. Recovery and recorded result

- Pausing the isolated Host for 23 seconds after approval showed the [pending result](real-host-b5199fe-b-runner-disconnected.png). After reconnection, the Host received three queries for the original operation, with one begin and one answer in total and zero cancels. The market stayed open until the user chose an action. The separate background trial also finished, with one query close to the background transition.
- With another computer [selected in the market](real-host-b5199fe-b-other-device-market.png), Go to Installed from the [result sheet](real-host-b5199fe-b-result-sheet.png) took the user to the record's computer and [its installed list](real-host-b5199fe-b-installed-list.png).
- **6n**. A same-source local reinstall of Local Runner 1.0.0 through the desktop market service changed the installation revision. The [phone result](real-host-b5199fe-b-same-version-local-replacement.png) preserved the historical success and said it could not verify the current installation. The phone's installed-state response was unattributed and had no operation ID, before and after the Host restart.
- **6o**. The directory advanced to 1.0.1 with an added permission while the phone's original 1.0.0 remained installed. The installed-state response reported an available update and attributed the installed copy to the original phone operation, before and after the Host restart. The phone [showed the completed result](real-host-b5199fe-b-catalog-ahead-result.png). The phone had already seen success before the restart, so the first UI resolution only after receipt expiry was not captured. The temporary catalog release was reverted.
- **Step 7**. Removing the isolated Host from the in-app device management page removed it from a fresh phone roster. The real installation conclusion still existed in the phone's state but had been marked read when the sheet was closed before removal. The post-removal result sheet was therefore not captured. The test for the unavailable computer message and suppression of Go to Installed passed on this iOS commit.

[Protocol evidence](protocol-evidence.json) contains projected fields and event timing only. Screenshots mask machine names and the repository account.

The Metro log check reported a rejected local debugger connection from this test's initial inspector probe. Warnings included JS stalls and device-link timeout and offline events during the session. The scoped phone and Host log scan found no matching Git credential or repository-account strings.
