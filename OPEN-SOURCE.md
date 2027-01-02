# Open Source Contributions

I contribute to open source alongside my business development work. This page
tracks where I am active and what state each piece of work is in.

## Active tracks (October 2026)

- **Chatwoot** — issue #16368: numeric custom attribute value 0 showed as
  empty. My fix is open as Draft PR #16373.
- **Chatwoot** — issue #16340: email threads split across conversations when
  replies arrive in quick succession. Approach shared, waiting on maintainers.
- **Chatwoot** — issue #16354: deleting a Super Admin from the agent list also
  deletes the account. Approach shared, waiting on maintainers.
- **ERPNext** — issue #61801: the desk client ignores the row-wise round tax
  setting. Fix is ready on my fork; the repo only accepts PRs from
  collaborators, so the change is linked on the issue.
- **Listmonk** — issue #3301: campaign list selector drops selected lists when
  clicking outside the field. Approach shared, waiting on maintainer direction.

## How I work

- I read the full issue and the related code before proposing anything.
- I pick issues that are small and well scoped, and I say plainly when a fix
  is beyond my current reach.
- My GitHub streak is kept with real work only, never filler commits.

Projects I follow and contribute to: Chatwoot, ERPNext, Listmonk, Twenty.

## Late October 2026 updates

- **Chatwoot** — issues #16382 (onboarding form accessible names) and #16383 (sidebar and mobile menu accessible names): approach shared 24 Oct, waiting on maintainers.
- **Chatwoot** — PR #16373 (Draft): false-value spec case added 26 Oct; a commenter confirmed on 28 Oct that both 0 and false are covered. Still Draft, awaiting maintainer review.
- **ERPNext** — issue #61801 closed 24 Oct via the maintainer's own PR; my fork fix was not merged.
- **Listmonk** — issue #3314 claimed 27 Oct; closed the same day by the maintainer's own commit. Not my merged work.
- **Listmonk** — issue #3320 claimed 28 Oct; the maintainer deleted the claim comment and self-assigned the issue, so I am no longer pursuing it.
- **Listmonk** — issue #3325 (inline images pasted into the editor never embed): picked 29 Oct, fix point verified in ApplyInlineImages; claim comment could not be posted yet — GitHub is currently refusing to save comments, retry pending.
- **Listmonk** — issue #3325 update 30 Oct: claim comment retry also blocked by the same GitHub save error; the block is still in place, retry pending.

- **Listmonk** — issue #3325 update 1 Nov: claim retry still blocked by the same GitHub save error; kabeer7121's analysis comment was also deleted from the issue, which now shows 0 comments. Retry pending.
- **Listmonk** — issue #3325 update 4 Nov: claim retry still blocked by the same GitHub save error on listmonk; ERPNext comments post cleanly, so the block looks listmonk-specific. Retry pending.

## December 2026 updates

- **Chatwoot** — issue #16368 was re-confirmed on 15 Dec on the latest
  develop: a Number custom attribute set to 0 still shows "Enter value"
  after a reload. I re-checked `OtherAttribute.vue` on develop on 29 Dec
  and the three `||` fallbacks my PR replaces are still there, so the bug
  is still unfixed upstream.
- **Chatwoot** — PR #16373 is still open as a Draft and now conflicts with
  develop, so it needs a branch update and conflict resolution before it
  can go to maintainer review.
- **Listmonk** — issue #3325 closed as completed on 1 Nov, so the claim
  retry noted above is no longer pending and that track is closed. Not my
  merged work.
- **Chatwoot** — issues #16340, #16354, #16382 and #16383 are still open
  with no assignee as of 29 Dec, still waiting on maintainer direction.

## January 2027 updates

- **Listmonk** — issue #3472 (SES bounces rejected when the SNS topic uses
  SignatureVersion 2): I reported and tracked this on 30-31 Dec, with the
  planned fix noted in my tracker issue #3. The maintainer closed it on
  31 Dec 2026 with his own commit adding SignatureVersion 2 support
  (`x509.SHA256WithRSA` when `SignatureVersion` is "2"), so no fork or PR
  from me is needed and that track is closed. Not my merged work.
