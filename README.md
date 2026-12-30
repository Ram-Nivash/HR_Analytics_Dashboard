# HR Analytics Dashboard (Tableau)

An end-to-end, interactive **Human Resources Analytics Dashboard** built in **Tableau Public** with a custom dark-mode UI designed in **Figma**. The workbook provides HR managers with both a high-level **Summary View** for tracking headcount, demographics, and compensation trends, and a granular **Employee Records View** for individual record lookup.

> Built following the [Complete HR Tableau Project End-to-End](https://youtu.be/UcGF09Awm4Y) guide by Data with Baraa.

## Key Features

### 1. HR Summary Dashboard
Organized into three analytical sections:
- **Overview:** Big-number KPIs (Active, Hired, Terminated) paired with dual-axis line + area trend charts over time, a ranked Department breakdown by status, HQ (New York) vs. Branch comparison, and a layered US State & City map.
- **Demographics:** Gender & attrition donut charts, an Age Group vs. Education Level heat map with marginal bar charts, and an Education Level vs. Performance Rating heat map highlighting top performers.
- **Income Analysis:** A barbell (dumbbell) chart comparing average male vs. female salaries across education levels (e.g., Bachelor's and PhD pay gaps) and an Age vs. Salary scatter plot by job title with average reference lines.

### 2. Employee Records (Detailed View)
- Custom-formatted employee table built with `AVG(-1.0)` placeholder columns to combine multiple fields and icons per cell.
- Displays Employee ID, Full Name, Gender icon, Age, Education, Job Title, Department, Location (HQ vs. Branch), Salary, Status, Hire/Termination dates, and an inline **Length of Hire** horizontal bar chart.
- Collapsible, per-column quick filters that dynamically expand the table area when hidden.

### 3. Interactivity & UX Design
- **Custom Dark Theme:** Built with a 4-color palette (dark gray, light gray, Persian green for Hired, and royal fuchsia for Terminated) and custom Figma-exported gradient backgrounds with rounded containers.
- **Viz in Tooltip:** Embedded mini-charts inside tooltips for instant drill-downs (Department → Job Titles, Location → States → Cities, Age Group → Exact Ages).
- **Dashboard Controls:** Left-hand navigation sidebar to switch views, collapsible Quick Filter panel (`Status`, `Location`, `Gender`, `Hire Year`), cross-filtering via dashboard actions, a floating Info/Guide overlay, and one-click PDF/Image export buttons.

## Dataset
- **Source:** Synthetic `Human Resources.csv` generated with Python (`Faker` library)
- **Records:** 8,950 hired employees (including 966 terminated)
- **Fields:** `Employee ID`, `First Name`, `Last Name`, `Gender`, `State`, `City`, `Education Level`, `Birth Date`, `Hire Date`, `Term Date`, `Department`, `Job Title`, `Salary`, `Performance Rating`

## Tools & Technologies
- **Tableau Public** (`.twbx` packaged workbook, calculated fields, hierarchies, table calculations, Viz in Tooltip, dashboard actions)
- **Figma** (Custom dark-mode background layouts, gradients, shadows, rounded cards)
- **Draw.io** (Wireframing and nested horizontal/vertical container planning)

## Project Structure
```text
├── HR_Dashboard.twbx        # Packaged Tableau workbook (data + visuals)
├── Human Resources.csv      # Raw HR dataset
├── Assets/                  # Custom icons, logo, and Figma background images
└── Mockups/                 # Draw.io container layout blueprints
