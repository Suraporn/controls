# Nate Puangpanbut: Control, Automation & Instrument Engineering Portfolio

**Live site → [suraporn.github.io/controls](https://suraporn.github.io/controls/)**

This is my portfolio as a control, automation and instrument engineer. I have about 10 years of hands-on plant experience in DCS/PLC systems, control and interlock design, PID tuning, advanced process control, HVAC and field instrumentation.

## What's on the site

It's a main page plus a ladder logic page:

- **Selected projects:** four personal PLC ladder logic projects (on `ladder.html`, with diagrams, Studio 5000 rung text and test cases), control and interlock design, VSD and boiler energy savings, adaptive and long-dead-time PID, control performance monitoring, analyzer upgrades, P&ID digitization, shutdown leadership, HVAC and instrument reliability.
- **Experience:** controls and instrumentation roles, plus a summary of my data science work.
- **Skills:** platforms, equipment, standards (IEC 61508/61511, Foundation Fieldbus) and project delivery.
- **Education & training**, and a downloadable résumé.

My data science portfolio is at [suraporn.github.io/ds](https://suraporn.github.io/ds/).

## Built with

Plain HTML and CSS, with no build step. It's hosted free on GitHub Pages.

```
home.html         Main page
ladder.html       PLC ladder logic projects (diagrams, rung text, test cases)
index.html        Redirects to home.html
style.css         Styles
images/           Profile photo, favicon, ladder diagrams (images/ladder/)
files/resume.pdf  Downloadable résumé
files/ladder/     Rung text for each ladder project
```

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Updating

- **Add a project:** copy one of the `<div class="card case">` blocks in `home.html`.
- **Update the résumé:** replace `files/resume.pdf`, then bump the `?v=` number on its link in `home.html` so browsers fetch the new file.
- **Style changes:** after editing `style.css`, bump the `?v=` number in its link.

## Contact

nate.puangpanbut@gmail.com · [LinkedIn](https://www.linkedin.com/in/suraporn/)
