<!-- GitHub username placeholder for reuse: replace Roshan2059 throughout. Keep assets/banner.png beside the README in the assets folder. -->
<p align="center">
  <img width="100%" src="./assets/banner.png" alt="Roshan Panta · QA Engineer" />
</p>

<p align="center">
  <img width="600" src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=21&amp;duration=2800&amp;pause=1600&amp;color=109D97&amp;center=true&amp;vCenter=true&amp;width=600&amp;height=44&amp;lines=What+happens+on+the+second+login%3F;What+if+the+connection+drops%3F;Does+the+audio+actually+play%3F" alt="What happens on the second login? What if the connection drops? Does the audio actually play?" />
</p>

I’m **Roshan**, a QA engineer based in **Kathmandu, Nepal 🇳🇵**. I test how mobile apps, desktop clients, and APIs work together. My favorite bugs show up when someone switches devices halfway through a task.

<p align="center">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-0B2034?style=for-the-badge" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0B2034?style=for-the-badge&amp;logo=javascript&amp;logoColor=F7DF1E" />
  <img alt="Postman" src="https://img.shields.io/badge/Postman-0B2034?style=for-the-badge&amp;logo=postman&amp;logoColor=FF805B" />
  <img alt="Android" src="https://img.shields.io/badge/Android-0B2034?style=for-the-badge&amp;logo=android&amp;logoColor=47E5AE" />
  <img alt="iOS" src="https://img.shields.io/badge/iOS-0B2034?style=for-the-badge&amp;logo=apple&amp;logoColor=white" />
  <img alt="Desktop" src="https://img.shields.io/badge/Desktop-0B2034?style=for-the-badge" />
</p>

## 🎧 Project spotlight &nbsp;·&nbsp; Radio playback audit

**Playwright · JavaScript** &nbsp; / &nbsp; In progress

A player can show a pause button while the stream is still buffering. I’m building a browser test that checks what happens after the click.

| Check | Evidence I want |
| :--- | :--- |
| Select a station | The player shows the station I chose. |
| Start playback | The playback clock advances across consecutive samples. |
| Switch stations | The stream changes and the previous player stops. |

The clock tells me the media is progressing. I still listen for silence or the wrong broadcast.

## 🔎 What would you test next?

> You send a message from your phone. It arrives on desktop. The recipient reads it, and the unread count drops to zero. Everything looks good. **Would you stop there?**

<details>
<summary><strong>See my next three checks</strong></summary>

1. **Sign out and back in.** Does the app announce a message the recipient already read?
2. **Reconnect a second device that was offline.** Does it pick up the latest read status or bring back the unread badge?
3. **Send a new message.** Does the recipient get exactly one fresh alert? A fix that silences every notification could pass the first two checks.

To narrow down a failure, I’d compare the message ID and read status in the API response with what each device displays. That gives the team a specific mismatch to investigate.

</details>

## 📈 GitHub activity

<p align="center">
  <a href="https://github.com/Roshan2059?tab=repositories"><img width="38%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Roshan2059&amp;theme=github_dark" alt="Roshan’s GitHub statistics" /></a>
  <a href="https://github.com/Roshan2059"><img width="59%" src="https://streak-stats.demolab.com/?user=Roshan2059&amp;hide_border=true&amp;background=0D1117&amp;ring=36D8C5&amp;fire=36D8C5&amp;currStreakLabel=36D8C5&amp;currStreakNum=FFFFFF&amp;sideNums=FFFFFF&amp;sideLabels=C9D1D9&amp;dates=9AABB9&amp;stroke=263745" alt="Contribution total and streaks" /></a>
</p>

<p align="center"><a href="https://github.com/Roshan2059"><img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Roshan2059&amp;theme=github_dark" alt="Contributions over the past year" /></a></p>

## 🤝 Let’s connect

I’d love to compare notes on flaky tests, cross-platform bugs, and what makes a good regression test.

<!-- CONTACT PLACEHOLDERS — replace YOUR_EMAIL@example.com and your-portfolio.example.com before publishing. -->
<p align="center">
  <a href="https://github.com/Roshan2059"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-13273B?style=for-the-badge&amp;logo=github&amp;logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/roshan-panta2059/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" /></a>
  <a href="mailto:YOUR_EMAIL@example.com"><img alt="Email" src="https://img.shields.io/badge/Email-106C70?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" /></a>
  <a href="https://your-portfolio.example.com"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-13273B?style=for-the-badge&amp;logo=githubpages&amp;logoColor=white" /></a>
</p>
