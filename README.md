# Battery compliance deadlines

An open dataset of battery regulatory deadlines across the European Union, the United States and Asia-Pacific, maintained by [The Battery Ledger](https://www.thebatteryledger.com).

Every entry names the instrument it comes from and links to a source that can be opened. Dates that depend on a delegated or implementing act are flagged, because those move. Free to use, including commercially, with attribution.

## Live file

```
https://embed.thebatteryledger.com/deadlines.json
```

Served with CORS enabled, so it can be fetched directly from a browser.

## What is in it

Thirty-six deadlines covering the EU Batteries Regulation, United States federal and state law, and battery regulation across China, Japan, South Korea, India and Australia.

Each entry carries:

| Field | Meaning |
|---|---|
| `id` | Stable identifier, safe to use as a key |
| `date` | ISO 8601. The date the obligation applies from, or the date a comment window closes |
| `region` | `EU`, `US` or `Asia` |
| `jurisdiction` | Full name of the jurisdiction |
| `type` | `compliance` or `consultation` |
| `title` | Short description of the obligation |
| `detail` | What it requires, and of whom |
| `instrument` | The article, annex, statute or agency notice it comes from |
| `source_url` | A link to that source |
| `conditional` | `true` where the date depends on a delegated or implementing act and may move |
| `applies_to` | Kinds of business it lands on: `lead`, `lithium`, `portable`, `lmt`, `ev`, `recycle`, `materials` |
| `calendar_url` | The human-readable calendar this entry appears on |

## Example

```javascript
const res = await fetch("https://embed.thebatteryledger.com/deadlines.json");
const data = await res.json();

// Everything still ahead, soonest first
const today = new Date();
const upcoming = data.deadlines
  .filter(d => new Date(d.date) >= today)
  .sort((a, b) => a.date.localeCompare(b.date));

// Only what lands on a lead-acid business selling into the EU
const mine = upcoming.filter(d =>
  d.region === "EU" && d.applies_to.includes("lead")
);
```

## Calendar feeds

The same deadlines are published as subscribable iCalendar feeds, each with a reminder thirty days before every date.

```
https://embed.thebatteryledger.com/eu.ics
https://embed.thebatteryledger.com/us.ics
https://embed.thebatteryledger.com/asia.ics
```

## Licence and attribution

Free to use, including commercially. The only condition is attribution: credit The Battery Ledger and link to https://www.thebatteryledger.com wherever the data is displayed.

## Accuracy

Every entry is checked against its original instrument. Where a figure cannot be verified from an authoritative source, it is left out rather than estimated. Dates conditional on a delegated or implementing act are marked as such rather than presented as fixed, and scope is stated where a rule treats battery categories differently.

This is a summary for orientation, not legal advice. Confirm every entry against the named instrument before relying on it.

## Corrections

Corrections are welcome and are logged publicly. Open an issue here, or email editor@thebatteryledger.com.

## Also from The Battery Ledger

- [Battery compliance](https://www.thebatteryledger.com/compliance) — the three calendars in full
- [Battery deadline reminders](https://www.thebatteryledger.com/battery-deadline-reminders) — filter the deadlines by what your business actually does
- [Tools and directories](https://www.thebatteryledger.com/tools) — company directory, supply chain map, chemistry map, material chokepoints
