# Game Hub

Το `index.html` είναι το homepage/μενού όλων των παιχνιδιών. Η λίστα φορτώνεται από το `games.json`.

## Προσθήκη νέου παιχνιδιού
1. Βάλε τον φάκελο του παιχνιδιού μέσα στο `games/`, π.χ. `games/my-new-game/`.
2. Βεβαιώσου ότι η αρχική σελίδα του παιχνιδιού είναι `index.html`.
3. Πρόσθεσε ένα νέο αντικείμενο στο `games.json`, π.χ.:

```json
{
  "id": "my-new-game",
  "title": "Το νέο μου παιχνίδι",
  "description": "Μια σύντομη περιγραφή.",
  "category": "Arcade",
  "url": "games/my-new-game/",
  "emoji": "🕹️",
  "status": "available"
}
```

Κάθε νέο παιχνίδι που προσθέτεις στο `games.json` εμφανίζεται αυτόματα στο homepage, χωρίς να πειράξεις το `index.html`.

## GitHub Pages
Ανέβασε όλα τα αρχεία και τους φακέλους του project στο ίδιο repository. Ενεργοποίησε GitHub Pages από Settings → Pages και επίλεξε το branch/folder που περιέχει το `index.html`.

Σημείωση: Το GitHub Pages είναι static hosting. Δεν μπορεί από μόνο του να ανιχνεύει κάθε νέο φάκελο παιχνιδιού. Η απλή και αξιόπιστη λύση εδώ είναι να προσθέτεις μία εγγραφή στο `games.json`. Το homepage τη διαβάζει και δημιουργεί αυτόματα την κάρτα.
