# Terra Nova Learning Academy — Engagement Dashboards

Two Tableau dashboards examining how employees at Terra Nova Coffee engage with the Terra Nova
Learning Academy, the company's internal set of corporate training courses.

**[View the project page →](https://ethanpochna-jpg.github.io/tnla-learning-academy-dashboards/)**

| | |
|---|---|
| **Final dashboard** | [Tableau Public](https://public.tableau.com/views/TNLA-dashboard-compressed/FinalDashboard) |
| **Exploratory dashboard** | [Tableau Public](https://public.tableau.com/views/TNLA-EDA-dashboard/Dashboard2) |
| **Tools** | Tableau Desktop, Python, Excel |
| **Context** | Graduate coursework, Analytics Design & Application |

---

## The data

Terra Nova Coffee is a real company. Whether the data supplied for these cases is real or synthetic
was never made clear to us. It covers employee information — with identifying fields redacted — and
records of engagement with the Learning Academy: which employees enrolled in which courses, through
which modality, and what proficiency they carried in and out.

## The assignment

The brief for the final case was to build a dashboard giving insight into how different groups at
the company engage with the training courses, and to compose survey questions aimed at understanding
that engagement better. The dashboard is the half of the deliverable represented here; the survey
questions were handled by my group members.

## Data preparation

The source material arrived as separate CSV files. Preparation meant merging them and running masked
search-and-count procedures to produce a single dataset in which each row constitutes an enrollment
instance, carrying with it the employee's information, the course's information, the enrollment's own
fields, and calculated columns derived from the enrollment and the enrolled employee.

Employees with no enrollments at all are retained as rows rather than dropped, so that
non-participation stays visible in any engagement measure. The finished table runs 9,877 rows —
5,789 real enrollments plus 4,088 non-enrolled employees — across 29 features, six of which are
redacted.

This preparation was done for the earlier case and carried forward into the final one, which is why
both dashboards belong to a single project rather than two.

## From exploration to layout

With the data prepared, the work moved into Tableau, and most of it was experimentation: reams of
data exploration and chart prototypes iterated through before the final dashboard layout was settled
on. The exploratory dashboard is the visible remainder of that phase — 30-plus worksheets and
100-plus calculated fields testing completion and learning gain against role, tenure, modality,
course duration, credits, and intake proficiency. It doubles as a showcase of the more advanced
Tableau technique in the project: parameter-driven percentile thresholds, level-of-detail expressions
fixed to location, and standardized learning-gain measures.

The final dashboard is what survived: a single filterable screen covering overall completion rate,
average intake proficiency, average net proficiency gained, and the relationship between completion
and learning gain.

## Attribution

**Earlier case (exploratory dashboard)** — sole author. All data handling and all Tableau work.

**Final case** — group project. I handled the bulk of the data work. Once I provided the prepared
data, chart sheets for half of the dashboard's charts were contributed by my teammates, and their
feedback on formatting was crucial to achieving the final polished aesthetic. My group members also
handled the survey-question deliverable, which is not included here.

## Contents

```
combine.py / combine.ipynb    Preparation script — see note below
data/raw/                     Source files as supplied
data/interim/                 The merged analysis table and its Excel intermediate
data/README.md                Provenance, schema, and grain notes
tableau/
  case1_eda_dashboard.twbx    Exploratory workbook (packaged, data embedded)
  case2_final_dashboard.twbx  Final dashboard workbook (packaged, data embedded)
docs/index.html               Project page (GitHub Pages) with both dashboards embedded
```

## Two honest notes

**The preparation script is empty.** `combine.py` and `combine.ipynb` are present at zero bytes —
the originals are no longer accessible. They are kept in place rather than deleted because they mark
where the work actually sat, and because a meaningful share of the data work happened inside Tableau
rather than upstream of it in Python. The merged output survives in `data/interim/`, and
`data/README.md` documents the schema, the grain, and enough of the join logic to rebuild the script
from the raw files. Doing so is the first item on the list.

**The data model is a single combined fact-and-attribute table.** Generally speaking this is a
terrible way to do things, and I would operate differently now. It did simplify operations in Excel
and Python as well as many operations in Tableau, and given the already simple nature of the data —
29 features, six of them redacted anyway — and the one-off nature of the dashboard, the approach was
somewhat justified. It is not something I would consider inside a production data pipeline: it
duplicates attribute data across every enrollment row, makes count-based measures easy to get wrong,
and would not survive the addition of a second fact grain. A star schema with enrollments as the
fact table and employees, courses, and locations as dimensions is the correct shape.
