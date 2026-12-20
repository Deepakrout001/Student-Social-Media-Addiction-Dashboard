# STUDENT SOCIAL MEDIA & MENTAL HEALTH — POWER BI DASHBOARD

An interactive multi-page Power BI report analyzing the relationship between student social media usage, sleep and lifestyle patterns, academic impact, and mental health indicators.

PACKAGE CONTENTS

Student Social Media Dashboard.pbix — Power BI report file containing the data model, report layout, theme, navigation and action icons, and visual assets.

## PROJECT OVERVIEW

KEY FEATURES & PAGES

- Overview / Title Page: Report entry point and navigation controls.

- Mental Health & Lifestyle: Country vs. health-band breakdown, addiction vs. mental health scatter analysis, and sleep vs. age trends.

- Academic Impact: Usage comparisons across academic levels and platform-level impact views.

- Relationships & Conflicts: Conflict-level distributions, student-level score tables, and relationship breakdowns.

- Interactive Story View: Bookmarked views and action buttons for quick perspective switching.

- Student Profile (Drill-Through): Detailed record view filtered by Student_ID from Relationships & Conflict.

<img width="990" height="554" alt="PBI SS 1" src="https://github.com/user-attachments/assets/12cffb9a-87cb-44ee-b33c-b7856387c152" />

## STEPS USED TO BUILD THE PROJECT

- Data Ingestion & Modeling

Loaded the student social media dataset into Power Query and organized the model around a star schema separating behavioral metrics from demographic attributes.

Added a custom calendar/date table where a native date dimension was missing, and verified relationships and cross-filter directions in Model view.

- Calculated Fields & DAX Measures

Created categorical bands (such as health and conflict tiers) and applied explicit sort-by-column ordering so text labels display in logical order rather than alphabetically.

Authored measures for averages, percentages, and counts using safe division and filter-context modifiers where slicer overrides were needed.

- Report Design & Interactivity

Applied visual hierarchy and report theming, embedding custom icons and registered media assets for navigation buttons.

Configured page slicers, bookmarks, selection toggles, and a drill-through page keyed on student ID.


## HOW TO USE THIS FILE

Open & Explore Locally on Power BI Desktop.
