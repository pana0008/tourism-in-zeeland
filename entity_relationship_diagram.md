```mermaid
flowchart TD
    Tourist["Tourist / Visitor"]
    Origin["Origin (Postalcode4)"]
    Municipality["Municipality (Gemeentecode, Gemeentenaam)"]
    Location["Location (Location, Locationcode, Resono-ID)"]
    Date["Date (Year, Month, Week)"]
    Resono["Resono & Partner Data Platform"]
    Visit["Visit (Visits, Unique, Recurring, Percentage_visits, Percentage_unique_visitors)"]
    CrossVis["Cross-visitation (Percentage)"]

    Tourist -->|"Travels from"| Origin
    Origin -->|"Located within"| Municipality
    Tourist <-->|"Visits & responds to crowding"| Location
    Tourist -->|"Travels during"| Date
    Location <-->|"Shares visitors across pairs via"| CrossVis

    Tourist -->|"Tracked via mobile & partner apps by"| Resono
    Resono -->|"Aggregates counts & origin shares into"| Visit
    Resono -->|"Computes cross-visit shares into"| CrossVis

    Location -->|"Measured in"| Visit
    Date -->|"Time-stamps"| Visit
    Date -->|"Time-stamps"| CrossVis
    Origin -->|"Recorded in"| Visit
    Municipality -->|"Recorded in"| Visit

    %% Causal Factors Associated with Entities
    Tourist --- CF_NoApp("Tourists without Tracked Apps")
    Location --- CF_LocBase("Location Baseline Popularity")
    Location --- CF_Weather("Weather: Temperature, Sun, Rain")
    Location --- CF_Traffic("Traffic Counts")
    Date --- CF_Season("Seasonality / Time of Year")
    Date --- CF_Day("Day of Week & Exact Date")
    Date --- CF_Events("Holidays & Local Events")
    Visit --- CF_HistVisits("Historical Visits (Earlier Weeks)")

    Outcome(("Visits per week (Outcome)"))

    CF_NoApp --> Outcome
    CF_LocBase --> Outcome
    CF_Weather --> Outcome
    CF_Traffic --> Outcome
    CF_Season --> Outcome
    CF_Day --> Outcome
    CF_Events --> Outcome
    CF_HistVisits --> Outcome
```
