# Sweet Aviation HubSpot training

Staff training for HubSpot. Live page: https://michaelneese-sa.github.io/hubspot-training/

Each finished course is recorded in **HubSpot Training Tracker** (Michael Neese's OneDrive) through the Power Automate flow "00 | Training | Record Course Completion".

## Add a new hire

Edit `roster.json` (pencil icon on GitHub) and add an entry, then **Commit changes**:

```json
 {
  "name": "First Last",
  "email": "first.last@sweetaviation.com",
  "teams": ["Maintenance"],
  "due": "2027-03-01"
 },
```

- `teams`: any of Customer Experience, Maintenance, Flight School, Instructor Team, Charter Logistics, Charter Sales, FBO, Executive Team.
- `due`: their first day (YYYY-MM-DD). Leave it out for the standard due date (February 12, 2027).
- Add the same person to the Roster sheet in the tracker so they show on the Status sheet.

The page picks up the change within a few minutes.
