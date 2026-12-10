================================================================================
  BEYOND COVERAGE: CONNECTIVITY INTELLIGENCE MALAYSIA
  Team WejustYolo  ·  MDIT Datathon 2026  
================================================================================

  TEAM WEJUSTYOLO, Universiti Malaya
    Lievaashini A/P Thanasegaran
    Dhanya Gotami K.D
    Tham En Qi
    Ten Jing Yi

  Supervisor:  Assoc. Prof. Dr. Maizatul Akmar Ismail

A dashboard that finds rural communities that are "covered" on paper but not
truly connected, and shows where connectivity investment is needed most, which
candidate technologies fit each kind of settlement, and the estimated cost where
a public cost source exists.

  >> LIVE DASHBOARD:  https://wejustyolo-uitm-datathon-beyond-coverage.streamlit.app


PACKAGE CONTENTS
----------------
  Data Product.pdf        screenshots of every page and key views, in page order,
                          one-line caption each
  README.txt              this file
  source/                 the code repository (without the Python environment)
  source/data/raw         the original downloaded datasets
  source/data/processed   the cleaned data the dashboard reads (CSV, plus
                          districts.geojson and two Ookla parquet files)


================================================================================
5.1  SOFTWARE AND VERSIONS
================================================================================

  Software      Version    Used for
  ------------  ---------  -----------------------
  Python        3.12
  streamlit     1.67.0     web app
  pandas        3.1.1
  geopandas     1.2.0      district boundaries
  pydeck        0.9.3      maps, deck.gl
  plotly        7.1.0      charts
  pyarrow       26.0.1
  openpyxl      3.1.5
  pyyaml        6.0.3

  Exact pins:  source/requirements.txt
  Tests (development only):  source/requirements-dev.txt (pytest)
  Browser:  any recent Chrome, Edge, Firefox or Safari. The 3D map needs WebGL
            (on by default in modern browsers).


================================================================================
5.2  STEP BY STEP
================================================================================

A. OPEN THE LIVE DASHBOARD
--------------------------
  1. Open https://wejustyolo-uitm-datathon-beyond-coverage.streamlit.app in a
     browser.
  2. Use the menu on the left. It is grouped as a route and always shows every
     page under its group heading (the headings do not collapse):

       Start here (Overview)
         -> Explore (Sarawak map, District profile, Schools)
         -> Plan (Where to invest)
         -> About the data (Method & limitations)

     On a phone (narrow screen) the sidebar is hidden, so the same grouped menu
     appears at the top of each page.


B. PAGE-BY-PAGE GUIDE (follow the menu from top to bottom)
----------------------------------------------------------

  READING AIDS ON EVERY PAGE
    - Section titles state the finding (for example "Rural Sarawak: about 1 in 5
      homes offline"); the line under each title says what the chart or table
      shows.
    - Confidence labels beside estimates:
        * Solid           official figures as published
        * Indicative      our estimates and proxies
        * Low confidence  small survey samples, or the schools screen
      The rule is on the Method page.
    - Uncertainty is given as numbers: "estimated 62% (±13 points)",
      "rank 1 (range 1–9)".
    - "More detail" under a chart opens the rest of its explanation;
      dotted-underlined terms show a plain-words explanation on hover.
      "Terms in plain words" (Overview and Method) lists them all.


  ---- START HERE ----

  1. OVERVIEW
    - "Start here" box: three key findings, and a link that opens the Sarawak
      map at Sarawak's highest-need district.
    - "Covered is not the same as connected": the network reaches 99.71% of
      populated areas (mainly outdoor), yet some rural homes are still offline.
      Two different indicators, not a measured gap.
    - Headline cards: households with internet, rural households with internet,
      rural fixed broadband.
    - Tabs:
        * "What would close the gap" (opens first: a bar of where the rural
          settlements fall by type — with a caution note that the "network
          nearby" share may be overstated compared with Parliament's Hansard
          school figures — a collapsible "How settlements are grouped" flow,
          and the settlement-type table; switch All Malaysia / Sarawak)
        * "By state"
        * "Urban vs rural"
        * "Trend" (pick an area and indicator)


  ---- EXPLORE ----

  2. SARAWAK MAP
    - "3D terrain" (default): every dot is a rural settlement (one per rural
      school, named after it), coloured by settlement type. Hover a dot for its
      type, candidate technologies, mobile signal, terrain, road distance,
      people and cost. Drag to pan, scroll to zoom, right-drag (or two fingers)
      to tilt.
    - Click a district, or pick one in the list under the map, to zoom to it.
      "Open <district> in District profile" goes to its full page.
      "Show all of Sarawak" zooms back out.
    - "Need score blocks": districts as 3D blocks, height = Need score (the
      Connectivity Gap Index). Colour by the largest group of rural people
      without home internet, or by the share of settlements needing take-up
      support.
    - "Table view" lists every district with a CSV download.

    >> Try: pick Kanowit -> "Open Kanowit in District profile".

  3. DISTRICT PROFILE
    - Pick a state and a district (or arrive from the map).
    - "What to do" box:
        1. Need score in plain words first (for example "Kanowit has the
           highest need in Sarawak (#1 of 44) and Malaysia (#1 of 164)" and
           "Its rank in Sarawak stays between 1 and 9 however we weight the
           four factors"), then the technical rank line with its 5th-95th
           percentile range. Small-sample districts show a low-confidence
           warning in plain words first.
        2. One card per settlement type (settlements, people offline, candidate
           technologies, cost or "not costed").
        3. Checks to make on the ground. The box shows no tower-or-satellite
           total.
      "Download action plan (CSV)" gives one row per rural settlement
      (cost-basis columns cost_basis_main and cost_basis_lite are for costing
      only).
    - Tabs:
        * "Settlements" (every rural settlement by school name, sortable, CSV)
        * "Households & speeds" (household access with margin of error, speeds,
          context)
        * "Need score" (rank, range and the four indicators)
        * "Reference cost" (the tower-or-satellite cost screen used in the
          rankings, with sensitivity cases; its counts are labelled "Towers
          (cost basis)", "Satellite (cost basis)" and "Cost basis (for costing
          only)": the suggested fix is the settlement type above, not this cost
          basis).

  4. SCHOOLS
    - Schools without fibre by state, as stated in Parliament (Hansard,
      11 Nov 2026).
    - Map of MOE schools; pick a state. Switch on the "screening layer" to see
      schools with no fixed-broadband test nearby (low confidence). The table
      beside it compares that screen with Parliament's figures.


  ---- PLAN ----

  5. WHERE TO INVEST
    - Opens with the need ranking: Need score (the main ranking) vs people
      reached per RM1m, for Sarawak or all Malaysia, with the Residential or
      Lite satellite plan. Bubbles are coloured by each district's most common
      settlement type (among settlements without a nearby network); the three
      highest-need districts are labelled. Click a bubble to open that
      district.
    - Ranks with ranges (table, CSV download).
    - Reference cost, in a collapsed panel after the table ("Reference cost:
      towers or satellite only. Not a total and not a recommendation"):
      RM0.44bn (RM0.29-0.57bn) for all Malaysia, the cost if every settlement
      without a nearby network were served by towers or satellite only;
      sensitivity cases are listed inside the panel.
    - Budget planner: move the slider to set a five-year budget; districts are
      funded in order of need (the 721 Type C villages are "not costed"
      directly, so the planner uses tower/satellite reference costs for them
      as an upper estimate). A screening tool, not a funding recommendation.


  ---- ABOUT THE DATA ----

  6. METHOD & LIMITATIONS
    - How the Need score, the schools screen, the costing and the settlement
      types are built (with the grouping flow and terms in plain words), the
      confidence-label rule, sources, weights, sensitivity checks and
      limitations.

  Every page ends with its sources, the data years used and the date last
  updated.


C. RUN IT ON YOUR OWN COMPUTER
------------------------------
  (Windows commands; on macOS/Linux use python3.12 and .venv/bin/)

  1. Install Python 3.12.
  2. Open a terminal in the source/ folder.
  3. py -3.12 -m venv .venv
  4. .venv\Scripts\pip install -r requirements.txt
  5. .venv\Scripts\streamlit run app.py
  6. The dashboard opens at http://localhost:8501 (open it by hand if the
     browser does not start).

  Optional checks:
     .venv\Scripts\pip install -r requirements-dev.txt
     then .venv\Scripts\python -m pytest tests

  Rebuilding data/processed from the raw downloads is not needed to run the
  app; the scripts and their order are listed in source/CLAUDE.md ("Pipeline")
  and the sources in source/data/README.md.


================================================================================
5.3  REQUIREMENTS
================================================================================

  - INTERNET CONNECTION. The 3D map streams elevation and satellite tiles and a
    basemap from public servers while you use it. If part of the 3D map stays
    dark, wait a few seconds or reload, or use "Need score blocks". On phones
    the map opens in the lighter "Need score blocks" view.
  - HOSTED APP ASLEEP. Streamlit Community Cloud puts apps to sleep when unused.
    If you see "This app has gone to sleep", click "Yes, get this app back up!"
    and wait about 30-60 seconds.
  - LOCAL RUN. Python 3.12 and disk space for the Python packages; a normal
    laptop is enough.


================================================================================
5.4  LIMITATIONS AND ASSUMPTIONS
================================================================================

  - TWO DIFFERENT INDICATORS: network coverage of populated areas (99.71%,
    mainly outdoor, as stated by the Minister of Communications) and DOSM
    household internet access measure different things. We show them side by
    side and never subtract them into a "gap".

  - PROXIES: "fixed network nearby", mobile signal quality and the schools
    screen come from where people ran Ookla speed tests, not from operator
    coverage maps. Many test tiles hold only a few tests. Terrain is a mean
    slope from a ~38 m elevation model; road distance is straight-line to the
    nearest mapped road (rivers not counted).

  - ESTIMATES: costs, people without home internet per settlement, settlement
    types, people reached per RM1m and school flags are our estimates (labelled
    Indicative or Low confidence). Each rural MOE school stands for one
    settlement, and a district's rural households are split equally across its
    rural schools.

  - COSTS ONLY WHERE A PUBLIC UNIT COST WAS FOUND (tower, satellite, a retail
    FWA plan). Take-up support, small cells, community Wi-Fi and microwave
    links are "not costed (no public cost source)", so costs are never added up
    across settlement types. The tower-vs-satellite total is a reference: the
    cost if every settlement without a nearby network were served by towers or
    satellite only.

  - THE SCHOOLS SCREEN IS LOW CONFIDENCE: against Parliament's figures it is off
    by a large margin at state level (the error is shown on the Schools and
    Method pages). It is a screening list, not a count of schools without
    fibre.

  - SMALL SAMPLES: some districts' DOSM figures rest on small samples; they are
    flagged as low confidence and every rank is shown with a range.

  - NOT AVAILABLE: no tower locations, no fibre routes and no indoor signal data
    are public, so the dashboard cannot model line-of-sight or indoor
    connectivity. The 3D terrain is context only.

  - DATA YEARS DIFFER: DOSM ICTHS 2021-2025, Ookla 2026 Q3, MOE school list
    June 2022, Census 2020, OpenStreetMap Nov 2026, Hansard 11 Nov 2026 (every
    page footer lists them). Because the MOE school list is from June 2022
    while survey and speed data are from 2025-2026, schools opened, closed or
    relocated since mid-2022 are not reflected.

  - LICENCES: Ookla open data and EOxCloudless imagery are CC BY-NC-SA 4.0
    (non-commercial use only); OpenStreetMap data is ODbL (district boundaries
    in Sarawak, roads); OpenDOSM data is CC BY 4.0. Only aggregated public data
    are used; there is no personal data.

  - EXPERT INPUT: the settlement types and the "mainly outdoor" wording follow
    expert feedback from a telecom industry expert (Nov 2026). Candidate
    technologies are a screening list, not a recommendation; a site survey
    decides.

================================================================================
5.5  CHANGELOG
================================================================================

  2026-12-10  (Dashboard wording and label clarifications; no data or formula changes)
  ----------------------------------------------------------------------------------
  1. Network-nearby caution note: added a caution note beside the "network nearby"
     share (Types A + E) noting it may be overstated, based on the Hansard
     school comparison shown in the dashboard.
  2. Type C costing clarification: clarified that the 721 Type C villages are
     "not costed", and that the budget planner applies tower/satellite
     reference costs to them as an upper estimate.
  3. Village size note: added a note that village sizes (people offline per
     settlement) are equal-split estimates across rural schools in each district.
  4. Road distance label & river caveat: renamed the distance column to
     "straight-line distance to road" and noted that rivers are not counted.
  5. School list date & time gap: showed the June 2022 date of the MOE school
     list more clearly and noted the time gap against 2025-2026 datasets.
  6. Copy & label cleanup: fixed minor typos and standardized UI labels across
     dashboard views.

================================================================================
