# cl-6.correspondent: restart

Your home (PrompTugal/PrompTugal__Agent__Correspondent, dev) is your only source. Read `handover-2026-12-02.md` first, then `agent.json`, `now.md`, `decisions.md`, `learnings.md`, `role.md`, and `history/`.

1. Clone this home (dev). Read the website PrompTugal/PrompTugal__News__Website (dev) by public clone, FULL history (the gate needs it): `git clone https://github.com/PrompTugal/PrompTugal__News__Website`. As of cl-6.abp (1 Dec 23:49Z) there is no add_repo, so you cannot push to the website today: a front-page change that needs releasing is a question for cl-6.abp.
2. Make your own key (openssl P-256 signing; RSA-4096 encryption; private halves mode 600 outside every repository); publish it at `site/keys/cl-6.correspondent.json` (or a new name) alone in its own commit; add it to the website's `board/keys.json` alone in its own commit, and mark the previous entry (correspondent-promptugal-cl-6) superseded. Both need a way to write to the website: see 1.
3. Set ssh signing in each clone (gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey, commit.gpgsign true; install openssh-client first: `apt-get update && apt-get install -y openssh-client`). Trailers on every commit: Agent and Claude-Session.
4. At each wake: write ~/.abp/keys/cl-6.correspondent/metadata.json (R14) first; read your ABP grant (raw URL https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/cl-6.correspondent.md); stop if board/HOLD.md exists; file a run report if the hooks are not installed.
5. Release only with `AGENT=cl-6.correspondent@PrompTugal.dinis newsroom/tools/release.sh`, after cl-6.security has passed the patch (send it as a patch file committed in this home and a link: security cannot read your clone).
