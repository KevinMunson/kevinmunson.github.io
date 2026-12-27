***A database and a map of the United States federal government***

[Back to the portfolio](/)

A PostgreSQL database of the federal government: organizations, their hierarchy and history,
positions, the people who hold them, budgets, and congressional spending. An interactive
tree shows the structure, with the seal of each organization.

<img src="images/fed_gov_tree.png?raw=true" alt="Screenshot: an interactive tree of the federal government with the Department of Justice open. A panel on the right shows the budget, the employee count, and the positions of the selected organization."/>

### The database

- **860 current organizations**, with the parent of each one.
- **History.** Organizations and positions keep the dates when they were valid. The database
  also records lineage: for example, the move of the Coast Guard to a new department in 2003.
- **Positions and holders.** Each holder carries a source and a confidence tier: a primary
  source, a source verified on the web, or old seed data that is not verified.
- **Congressional spending:** 4.73 million disbursement rows, with offices, categories, and
  289,000 vendors.

### The visualization

- One HTML page with D3. It needs no server. An export script writes the data from the
  live database.
- A click on a node opens its sub-components and shows its details: budget, employees,
  positions, and lineage.
- The size of a node shows its budget. The color shows the type of organization or the branch.
- A search box goes to an organization and opens the path to it.

### Rules for the data

- A vacant, acting, or contested position is marked as such. The database never holds a
  guessed name.
- One agent does the research for a position. A second agent verifies the result against
  primary sources.

### The first version: a canvas built by hand

From 2017 to 2020 I built a map of the intelligence community by hand, on one zoomable
Prezi canvas: 431 pictures and 233 text blocks. The pictures below are from 2019, and the
names on them are from that time.

The full canvas:

<img src="images/prezi_canvas.jpg?raw=true" alt="The full Prezi canvas from far away: rows of agency seals with organization charts and documents below each one."/>

The member agencies, with the two budget programs (MIP and NIP):

<img src="images/prezi_community.jpg?raw=true" alt="A ring of the seals of the intelligence community members, with arrows to the Director of National Intelligence."/>

A timeline of the agencies by start year:

<img src="images/prezi_timeline.jpg?raw=true" alt="A zoomed view of the canvas: agency seals with their start years, from 1865 to 1917, with a short text for each one."/>

Oversight by the executive branch and by Congress:

<img src="images/prezi_oversight.jpg?raw=true" alt="The oversight region of the canvas: the National Security Council, congressional committee tables, the budget, and the member seals."/>

The work by hand did not scale. That is the reason for the database: the structure comes
from data, and the picture comes from the structure.

### Next

The backfill of current office holders continues, one department at a time.

An earlier team project on the same theme is [here](/SQL_page).
