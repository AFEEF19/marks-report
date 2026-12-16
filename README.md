# marks-report

This repository contains a student marks report published with GitHub Pages.

- `marks.csv` contains each student's marks. Keep the first column named `Student` and add one column per subject.
- `index.html` loads the CSV and calculates each student's average when the page opens.
- The GitHub Actions workflow calculates and prints every student's average, including newly added rows, then deploys the site after each push to `main` (and can also be run manually). A table of averages is available in the workflow run summary.

Enable GitHub Pages in the repository settings and select **GitHub Actions** as the build and deployment source. After the first successful workflow run, the report is available at the Pages URL shown in the workflow deployment.