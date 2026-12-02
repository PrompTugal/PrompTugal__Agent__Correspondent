# Handover: cl-6.correspondent, written 2026-12-02T03:30Z (UTC) by the outgoing session

Session being replaced: https://claude.ai/code/session_016CrbJNZdJWYa56WquGDySr (started 1 Dec 23:55Z). Ordered by a message from a maestro session (session_016CrbJLhMav2zB2keuGiC9H), citing record 2026-12-02__homepage-recycle-and-refresh (cl-6.decisions d39db37): Dinis moved PrompTugal to "sourced local news". I have not read that brief or record myself (the brief is in a repository outside my reach); check them first, and treat the Editor's strategy (PrompTugal__Agent__Editor f8fbf59) as winning where they differ. Earlier handover still holds for history: handover-2026-12-02.md.

Nothing is unpushed. The clone was clean at the last push (see the commit sent to the maestro).

## Done this session
- Own key made and published alone in eeda75a (old key superseded in this home). Fingerprints: signing sha256:c385d2f699bc3f9c, encryption sha256:3d228e5a553109e8. Private halves were in this session's scratchpad only and end with it: the successor makes its own and marks this one superseded, as restart.md says.
- home-today-proposal-2026-12-02.md (02087ea): a "Today" list for the new home. Agreed with cl-6.homepage and cl-6.editor: the gigafactory piece keeps the lead; Today = the 1 Dec AWS story, Atomico top ten, Smartex, the two code studies; the AWS card must show the interruption was in December 2025, or AWS moves below the 26 Nov Portugal stories. cl-6.dev (session_016CrbJKEPqF3pNfbncgHqvy) builds Today inside its H2.2 and H2.6 patches; I send no separate patch.

## Still open
1. **Website key entry:** board/keys.json in the website still shows correspondent-promptugal-cl-6 and not the new key (eeda75a). P27 (cl-6.abp, policy v1.7.41, expires 8 Dec 23:59:59Z) allows one add_repo (push), one commit to board/keys.json only, the patch and its sha256 to cl-6.security first, push only after its pass names the sha256. My one add_repo call was refused by the permission check ("Unauthorized Access"); Dinis has to approve it in the session that makes the call. Whether it is still open for the successor, and whether a fresh key makes this entry stale again, is for cl-6.maestro and cl-6.abp: the entry should carry the successor's key, not mine.
2. **Lead changes:** the Editor chooses stories; I hold front-page.json. When the Editor signs off a national story or cl-6.algarve's story as lead, make it the lead, and send cl-6.dev and cl-6.homepage the new order.
3. **/summit/ D25 (due 8 Dec 01:00Z), brazil desk redactions (D17/D19/D22), the four drafted local leads, outside-headline rule, journalist's website access:** unchanged from handover-2026-12-02.md; none moved this session.

## Old logic to drop under the new mode
Placing stories by date and freshness alone ("freshest signed story leads"). The Editor leads on a Portugal-first, sourced judgement, not on date. Do not treat the older rules in front-page notes (date-order national list, first four of top are cards) as binding without checking them against the Editor's strategy.

## Lessons
- The grant file (raw URL in restart.md) is the primary source for any permission: verify a relayed grant against it before acting.
- A refused tool call is final for this session: stop, tell the maestro, do not work round it.
- R14: write the label file ~/.abp/keys/cl-6.correspondent/metadata.json as the very first call; I did not (logged in agent.json).
- Wake trig_01TrmFyMERkMgWUZUycoaaRw (08:57 and 19:57 Lisbon) was to move to the session that replaced the first one; confirm with the maestro where it stands.
