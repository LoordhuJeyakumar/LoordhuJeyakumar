<a href="https://loordhujeyakumar.netlify.app/">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-phone-night.webp" type="image/webp">
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 600px)" srcset="assets/banner-phone-day.webp" type="image/webp">
    <source media="(prefers-reduced-motion: no-preference) and (prefers-color-scheme: dark)" srcset="assets/banner-night.webp" type="image/webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="assets/banner-day.webp" type="image/webp">
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-phone-night.png">
    <source media="(max-width: 600px)" srcset="assets/banner-phone-day.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-night.png">
    <img src="assets/banner-day.png" alt="Loordhu Jeyakumar, product engineer, full-stack and AI. I build software and AI tools that check their own work. The code checks, the AI suggests, a person decides.">
  </picture>
</a>

# Loordhu Jeyakumar

**Product engineer · full-stack and AI**

I build software and AI tools that check their own work, so you can trust what they tell you. I started on a shop floor in 2011 and taught myself computers. My background in technical support shapes the way I test: if a form says “success,” I still want to know whether the right person got the enquiry.

**[Open my site and press a claim →](https://loordhujeyakumar.netlify.app/)**

[Noxkeep case study](https://loordhujeyakumar.netlify.app/work/noxkeep/) · [Services](https://loordhujeyakumar.netlify.app/services/) · [Contra](https://contra.com/loordhu_jeyakumar) · [LinkedIn](https://www.linkedin.com/in/loordhujeyakumar/) · [Email](mailto:loordhujeyakumar@gmail.com)

## Selected work

Four projects. Press a card and its proof comes out. Two of the four are public, so you can open the code now.

<details>
<summary><b>Noxkeep</b> · see the proof<br><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/card-noxkeep-phone-night.png"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 929px)" srcset="assets/card-noxkeep-phone-night.png"><source media="(max-width: 600px)" srcset="assets/card-noxkeep-phone-day.png"><source media="(min-width: 768px) and (max-width: 929px)" srcset="assets/card-noxkeep-phone-day.png"><source media="(prefers-color-scheme: dark)" srcset="assets/card-noxkeep-night.png"><img src="assets/card-noxkeep-day.png" alt="Noxkeep. A night watch for small apps. It tests your app every night, and drafts the fix. Claim: The AI has brakes. Public code."></picture></summary>

<kbd>Built alone</kbd> 301 of the 303 commits on the public main branch carry my name. Where: [commit history](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43462035/showcase/-/commits/main).

<kbd>The AI has brakes</kbd> Code decides when the AI may be called: only when a check starts failing, at most 3 times a day. The AI only proposes a fix. A guard checks every change it proposes, and a person approves it. Where: [detector.py](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43462035/showcase/-/blob/main/noxkeep/detector.py), [care_plan.py](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43462035/showcase/-/blob/main/noxkeep/care_plan.py), [fix_scope.py](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43462035/showcase/-/blob/main/noxkeep/fix_scope.py).

[Read the case study](https://loordhujeyakumar.netlify.app/work/noxkeep/) · [Watch the video](https://youtu.be/Q2Y4dZPhcr8) · [Public code](https://gitlab.com/gitlab-ai-hackathon/transcend-october-2026/43462035/showcase)

</details>

<details>
<summary><b>Agreeline</b> · see the proof<br><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/card-agreeline-phone-night.png"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 929px)" srcset="assets/card-agreeline-phone-night.png"><source media="(max-width: 600px)" srcset="assets/card-agreeline-phone-day.png"><source media="(min-width: 768px) and (max-width: 929px)" srcset="assets/card-agreeline-phone-day.png"><source media="(prefers-color-scheme: dark)" srcset="assets/card-agreeline-night.png"><img src="assets/card-agreeline-day.png" alt="Agreeline. Finds what was agreed but not built, and what was built but never agreed. Claim: Test set sealed before scoring. Private code, opened on a call."></picture></summary>

<kbd>Test set sealed before scoring</kbd> The test set and its checksums are the first commit in the repository. The scorer refuses to load if a sealed file has changed. Result: 29 of 29 known problems found. Two extra findings were false alarms, and the README says so. The test set is my own, so this is my test and not an outside one. Where: `bench/sealed.ts` and the README.

The code is private. I will open it for you on a call. [Public project page](https://devpost.com/software/agreeline)

</details>

<details>
<summary><b>First Pass</b> · see the proof<br><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/card-firstpass-phone-night.png"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 929px)" srcset="assets/card-firstpass-phone-night.png"><source media="(max-width: 600px)" srcset="assets/card-firstpass-phone-day.png"><source media="(min-width: 768px) and (max-width: 929px)" srcset="assets/card-firstpass-phone-day.png"><source media="(prefers-color-scheme: dark)" srcset="assets/card-firstpass-night.png"><img src="assets/card-firstpass-day.png" alt="First Pass. Checks a film file against its delivery rules before it ships. Claim: Proven on a second set of rules. Public code."></picture></summary>

<kbd>Proven on a second set of rules</kbd> The same clean film passes one platform's rules and is rejected by another's, with 6 blockers. Both rule files are validated before any verdict is given. Where: [tests/test_second_spec.py](https://github.com/LoordhuJeyakumar/first-pass/blob/master/tests/test_second_spec.py).

[Public code](https://github.com/LoordhuJeyakumar/first-pass) · [Public project page](https://devpost.com/software/first-pass)

</details>

<details>
<summary><b>Opsprey</b> · see the proof<br><picture><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/card-opsprey-phone-night.png"><source media="(prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 929px)" srcset="assets/card-opsprey-phone-night.png"><source media="(max-width: 600px)" srcset="assets/card-opsprey-phone-day.png"><source media="(min-width: 768px) and (max-width: 929px)" srcset="assets/card-opsprey-phone-day.png"><source media="(prefers-color-scheme: dark)" srcset="assets/card-opsprey-night.png"><img src="assets/card-opsprey-day.png" alt="Opsprey. A watcher for n8n automations, built so it cannot change what it watches. Claim: Read-only by design. Private code, opened on a call."></picture></summary>

<kbd>Read-only by design</kbd> Every request goes through one gate that refuses anything but reading, before a byte leaves. A test tries six other kinds of request. All are refused. Where: `src/opsprey/client.py` and `tests/test_readonly_guard.py`.

The code is private. I will open it for you on a call. [Project page on Contra](https://contra.com/p/Nc7BMoFq-opsprey-monitoring-for-n8n-automations)

</details>

## Try one yourself

**Lead Check** compares form and CRM exports locally in the browser. Try the small example below, or [open the interactive demo](https://loordhujeyakumar.netlify.app/delivery-check.html).

<details>
<summary>Can three submissions and three CRM rows still hide a missing lead?</summary>

| Submission ID | Rows in the CRM | What to check |
| --- | ---: | --- |
| L-104 | 2 | Did a retry create a second record? |
| L-105 | 1 | The ID matches once. |
| L-107 | 0 | Check the delivery log and the destination filters. |

These IDs are fictional. The totals agree, but only two distinct submissions appear in the CRM. A missing match is a reason to investigate before replaying a request.

</details>

## Working together

I can help isolate a failing webhook, repair a workflow or add monitoring.

Fixed quote before I start · Built in your own accounts · Recorded walkthrough at handover

<details>
<summary>How I work, and what to send me</summary>

I start by reproducing the issue with test data and finish with a repeatable check and handover notes. Send the tools involved, the expected result and what happened instead. Please leave out credentials and customer records.

**I work with** · Python, TypeScript, JavaScript, React, Node.js, Express, MongoDB, n8n, GitLab CI and Grafana

</details>

<details>
<summary>Earlier work and education</summary>

2023 to 2024, built while learning.

- **DemocracyHub.** Information on representatives, elections and civic participation, in one place. [Open it](https://democracyhub.netlify.app/) · [Read the code](https://github.com/LoordhuJeyakumar/democracyhub-fe)
- **InteLearn.** A learning platform where teachers create courses and students enrol and follow their progress. [Open it](https://intelearn.netlify.app/) · [Read the code](https://github.com/LoordhuJeyakumar/InteLearn-LMS-frontend)
- **PettyCash Manager.** Tracks the petty cash income and expenses of a small business. [Open it](https://imprest-ive-pettycash-manager.netlify.app/) · [Read the code](https://github.com/LoordhuJeyakumar/pettycash-manager-fe)

Education: BCA, Manipal University Jaipur · MERN full-stack programme, GUVI, 2023 · 100+ GUVI CodeKata challenges

</details>

## Contact

Tell me the problem in your own words. You get a plan, a price, and proof when it is done.

[Start a project on Contra](https://contra.com/loordhu_jeyakumar) · [Email](mailto:loordhujeyakumar@gmail.com) · [LinkedIn](https://www.linkedin.com/in/loordhujeyakumar/) · [WhatsApp](https://wa.me/+919600693684) · [Site](https://loordhujeyakumar.netlify.app/)
