# Assignment 2 - Good Chart Design

## Overview
This repository contains the code and analysis for Assignment 2: Good Chart Design. The main goal of this assignment is to practice visualization design critiques, analyze chart components, apply visual encoding theory, and design information-rich charts. The dataset represents IT tickets received and processed over the past year.

## Objective
The assignment aims to:
- Critique and improve a given visualization.
- Highlight the impact of staff shortages on IT team productivity.
- Apply Bokeh for interactive data visualizations.
- Explore alternative data encodings and chart types.
- Design a final chart suitable for presenting to management.

## Scenario
You manage an IT team that has recently lost two members. To understand the impact of reduced staffing on productivity, you visualize monthly trends of tickets received and processed. The initial goal is to identify gaps caused by staff shortages and use these insights to justify additional hires.

## Data
The dataset includes:
- `month`: Month of the year (1–12)
- `received`: Number of tickets received
- `processed`: Number of tickets processed
- `difference`: Difference between received and processed tickets
- `open_tickets`: Cumulative number of tickets not handled yet

Example:
| month | received | processed | difference | open_tickets |
|-------|---------|-----------|------------|--------------|
| 1     | 160     | 160       | 0          | 0            |
| 2     | 184     | 184       | 0          | 0            |

## Technologies Used
- Python 3
- Jupyter Notebook
- Pandas
- Bokeh (for interactive visualizations)
- NumPy

## Analysis & Visualizations
1. **Initial Chart**: Bar chart of received vs. processed tickets.
2. **Design Critique**:
   - Colors may not be intuitive.
   - X-axis labeled with numbers instead of month names.
   - Legend and title placement do not emphasize key insights.
3. **Data Processing**:
   - Computed differences and cumulative open tickets.
4. **Alternative Visualizations**:
   - Line chart for received vs processed tickets.
   - Stacked bar chart showing open tickets.
5. **Final Chart**:
   - Combined bar chart for received and processed tickets.
   - Line and points for open tickets.
   - Labels for open tickets.
   - Improved styling (colors, gridlines, legend, title, axis labels).

## Usage
1. Clone the repository:
```bash
git clone https://github.com/yourusername/assignment2-good-chart-design.git
