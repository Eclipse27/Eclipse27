<a href="https://rajatpandey.is-a.dev/byte"><img src="./assets/byte.jpg" width="100%" alt="Rajat Pandey · Software and Cloud Engineer in Chennai, India · Enter Byte Machine"></a>

<p align="center">
  <a href="https://rajatpandey.is-a.dev/"><img src="./assets/portfolio.svg" alt="Portfolio" height="37"></a>
  <a href="https://rajatpandey.is-a.dev/resume.pdf"><img src="./assets/resume.svg" alt="Résumé" height="37"></a>
  <a href="https://www.linkedin.com/in/rajat-pandey-343b9428b/"><img src="./assets/linkedin.svg" alt="LinkedIn" height="37"></a>
  <a href="mailto:rajatpandey27119@gmail.com"><img src="./assets/email.svg" alt="Email Rajat" height="37"></a>
</p>

## `01`  /  Hello, world

I’m Rajat, a final-year **CSE student specialising in cloud computing at SRM IST**. I like figuring out what software should do when a forecast is wrong, a server runs out of memory or a farm loses its internet connection.

Right now I’m building **[NourishNet](https://github.com/Eclipse27/NourishNet)**. The question that got me started was simple. If two vans deliver the same amount of food, how do we tell which plan treated the NGOs more fairly?

**Open to software, backend and cloud roles across India** · Class of 2027 · AWS Academy Graduate

## `02`  /  Project library

<img width="100%" src="./assets/results.svg" alt="NourishNet routed 1,867.9 kg across nine simulations. FraudLens tested 550 synthetic claims. SmartKhet made local decisions in about 4 ms.">

| Repository | What I worked on |
| --- | --- |
| **[NourishNet](https://github.com/Eclipse27/NourishNet)** | Food allocation and routing with expiry constraints. In nine simulations, our team routed **1,867.9 kg** with no delivery past its safety margin. [Case study ↗](https://rajatpandey.is-a.dev/projects/nourishnet) |
| **[FraudLens AI](https://github.com/Eclipse27/fraudlens-ai)** | I deployed and monitored the team’s insurance audit system on AWS. We tested it with **550 synthetic claims**. The deployment is now offline. [Case study ↗](https://rajatpandey.is-a.dev/projects/fraudlens) |
| **[SmartKhet](https://github.com/Eclipse27/SmartKhet)** | A local fog node makes irrigation decisions in **about 4 ms** and syncs with the cloud when connectivity returns. |
| **[Energy forecasting](https://github.com/Eclipse27/Energy_Consumption_Forecasting)** | We compared four models across **500 households**. I co-authored the paper presented at IDCIoT 2026. |
| **[Feedify](https://github.com/Eclipse27/feedify)** | My allocation algorithm reduced the Gini coefficient from **0.725 to 0.600** against random allocation in simulation. |
| **[TrackIndia](https://github.com/Eclipse27/TrackIndia)** | Flight and train positions stream onto a live map with arrival estimates and delay alerts. |

## `03`  /  Engineering log

<details>
<summary><b>Why did I stop trusting a food forecast?</b></summary>

NourishNet’s surplus model scored only 0.097 on operational R². If we sent a van based on that prediction, it could arrive at a kitchen with nothing to collect. We used donor-confirmed quantities for dispatch and checked that every drop left at least an hour of shelf life.

[Explore the planner](https://nourishnet-delta.vercel.app)

</details>

<details>
<summary><b>How did I fit a 305 MB dependency on a 1 GB AWS instance?</b></summary>

FraudLens kept failing while installing XGBoost on Elastic Beanstalk. Download size alone didn’t explain it. The installation needed more working memory than the instance had. Adding 2 GB of swap let the install finish. Next time I’d check peak memory before retrying a deployment.

[Read the deployment notes](https://rajatpandey.is-a.dev/projects/fraudlens)

</details>

<details>
<summary><b>Quick challenge · Can you spot the forecasting bug?</b></summary>

You have a year of hourly energy readings. You randomly split the rows into training and test sets. The model looks great. Would you trust it to forecast next month?

<details>
<summary>Reveal my answer</summary>

I’d rerun the test first. Random splitting can put later data in training and earlier data in testing. I’d train on earlier months, hold out the latest month, and fit preprocessing only on the training data. That gives the model the same information it would have on forecast day.

</details>
</details>

## `04`  /  Toolbox

**Languages** · `Python` `TypeScript` `JavaScript` `SQL` `C`<br>
**Applications** · `FastAPI` `React` `Next.js` `Node.js` `WebSockets`<br>
**Infrastructure** · `AWS` `Docker` `Terraform` `CloudWatch` `Git`<br>
**Data** · `PostgreSQL` `DynamoDB` `Pandas` `scikit-learn` `XGBoost`

<details>
<summary><b>GitHub streak</b></summary>


<p align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=Eclipse27&background=17110D&border=53371F&ring=FFB45E&fire=F4A86E&currStreakNum=FFF1DD&currStreakLabel=FFAC52&sideNums=FFF1DD&sideLabels=FFB45E&dates=CFA782&stroke=53371F" alt="GitHub streak" />
</p>


<br/>

</details>


<details>
<summary><b>Bonus level · Find the third world</b></summary>

1. Open [Byte Machine](https://rajatpandey.is-a.dev/byte) and press **T** to earn your first badge.
2. Type `mountain`. Catch the shooting star and make a wish.
3. Recover the frozen USB near **Skills**, then switch back to Byte.
4. Click the little robot, plug in the USB and enter **The Void**.

Stay in the same browser so your discoveries travel with you.

</details>

<br>

<a href="https://rajatpandey.is-a.dev/byte"><img width="100%" src="./assets/footer.svg" alt="Visit Byte Machine and type coffee in the terminal"></a>
