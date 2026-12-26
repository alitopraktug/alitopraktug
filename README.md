# Ali Toprak Tuğtekin

Final-year Computer Engineering student in Ankara, graduating in February 2027.

I build data, AI and backend systems. I measure how well they work and write down where they fall short.

Open to junior **software**, **AI** and **data engineering** roles from 15 January 2027, in Ankara or Istanbul. [LinkedIn](https://linkedin.com/in/ali-toprak-tu%C4%9Ftekin-b97b11341/)

## [YediCan](https://github.com/alitopraktug/yedican): AI agents that survive a crash

It records every step of an agent's long job. When the process running it dies, another one continues after the last finished step.

<a href="https://alitopraktug.github.io/yedican/"><img src="images/yedican.gif" width="100%" alt="An agent works through seven steps, its worker is killed in the fifth, and another worker repeats only that step and finishes"></a>

More than 3,000 worker processes were killed on purpose in three test runs. No recorded step was lost or done twice.

**[Kill an agent yourself, in the browser](https://alitopraktug.github.io/yedican/)** · [Code](https://github.com/alitopraktug/yedican)<br>
<sub>Python, PostgreSQL, FastAPI, Next.js, Docker, Kubernetes, Prometheus</sub>

## More projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/alitopraktug/krediradar"><img src="images/krediradar.png" alt="196 loans drawn as dots: 21 of the 26 problem loans are among the 41 that were reviewed first"></a>

**[KrediRadar](https://github.com/alitopraktug/krediradar)**<br>
Credit-risk pipeline on 1,056,320 real, anonymised bank transactions. Tested on loans from a year the model had not seen.<br>
<sub>dbt, DuckDB, Airflow, MLflow, FastAPI</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/alitopraktug/makinenabiz"><img src="images/makinenabiz.png" alt="Dashboard with one motor in a critical state, waiting to be assigned to a technician"></a>

**[MakineNabız](https://github.com/alitopraktug/makinenabiz)**<br>
Machine monitoring from sensor to work order, with a phone app for technicians. Stores 400 simulated readings per second at p95 72 ms. The warning rule was also tested on real NASA bearing data, false alarms included.<br>
<sub>MQTT, PostgreSQL, FastAPI, Next.js, Flutter</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/alitopraktug/botsinavi"><img src="images/botsinavi.png" alt="Report comparing three versions of a chatbot, with pass rates of 59, 72 and 82 percent"></a>

**[BotSınavı](https://github.com/alitopraktug/botsinavi)**<br>
Tests Turkish customer-service chatbots before customers meet them. Over three versions of a bot, the pass rate went from 59% to 82% and leaks of a secret code from 6 to 0.<br>
<sub>Python, Ollama, LLM judge, statistics</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/alitopraktug/docflow"><img src="images/docflow.png" alt="Review screen: a scanned invoice on the left, its extracted fields on the right, uncertain ones marked"></a>

**[DocFlow](https://github.com/alitopraktug/docflow)**<br>
Turns invoices and photos of them into checked tables. Every value links to its place on the page. Values it cannot verify go to a person.<br>
<sub>FastAPI, Tesseract OCR, SQLite, Docker</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/alitopraktug/bank-churn-platform"><img src="images/bank-churn.png" alt="Dashboard with a holdout AUC of 0.8402 and a lift of 4.62 in the top 10 percent"></a>

**[Bank Churn Platform](https://github.com/alitopraktug/bank-churn-platform)**<br>
From raw bank exports to a monitored churn model and guarded text-to-SQL, on synthetic data. A simple model did as well as XGBoost: AUC 0.84, with 4.6 times more churners than random in its top 10%.<br>
<sub>dbt, Airflow, scikit-learn, MLflow, FastAPI</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/alitopraktug/sonlokma"><img src="images/sonlokma.png" alt="Three phone screens: nearby packages, a package in detail and the pickup receipt with a QR code"></a>

**[SonLokma](https://github.com/alitopraktug/sonlokma)**<br>
Marketplace for surplus food in discounted surprise packages, built in a team of three and not released yet. I work on the Flutter customer app and the design.<br>
<sub>Flutter, Node.js, PostgreSQL, Docker</sub>

</td>
</tr>
</table>

## Also

- **[SyncNotes](https://github.com/alitopraktug/syncnotes)**: notes that work offline, then sync and resolve conflicts.
- **[ModelPulse](https://github.com/alitopraktug/modelpulse)**: finds data drift and drops in model quality.
- **[Katkı Tarayıcı](https://github.com/alitopraktug/katki-tarayici)**: explains food additives from a barcode or a photo of the label.
- **[Reklamdaki Oyun](https://github.com/alitopraktug/reklamdaki-oyun)**: a Unity game that makes the fake games from ads playable.
- **Client websites**: [ViaFortis](https://www.viafortis.co.uk), an online shop for a UK fencing company, and [Konsept](https://konsept-phi.vercel.app), a store for exotic fruit.

## Tools

Python, SQL, TypeScript · FastAPI, PostgreSQL, Next.js, Flutter · dbt, Airflow, DuckDB, scikit-learn, MLflow · Docker, GitHub Actions, pytest
