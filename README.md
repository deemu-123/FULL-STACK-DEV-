# Full-Stack Development Coursework

A collection of web-development exercises and project files, including a weather app, a React task-list component, and a Node.js/MongoDB student-grade aggregation exercise. The repository also contains course PDFs and smaller HTML/CSS/JavaScript exercises.

## Projects

### Weather forecast — `week3/`
A browser app that searches for a city and displays current weather from [Open-Meteo](https://open-meteo.com/). It can also request browser geolocation. Open `week3/weatherforecast.html` in a browser; internet access is required. Location access generally requires `localhost` or HTTPS.

### Student grade summary — `student-grade-mongodb/`
A Node.js script that connects to local MongoDB, inserts sample student records, and aggregates subject marks into per-student summaries.

**Important:** the script calls `deleteMany({})` on `studentDB.students` before inserting its sample data. Run it only against a disposable local database, never against data you need to keep.

```sh
cd student-grade-mongodb
npm install
# Start MongoDB locally in another terminal
node app.js
```

### React task list — `TODOAPP/`
A React component that adds and deletes tasks and persists them in browser `localStorage`. This folder does not include a standalone React package/build configuration; use it within a configured React application.

### Other coursework
- `week1/` and `WEEK2/` — HTML, CSS, and JavaScript exercises
- Root-level PDFs — course submissions and project documents

## Requirements

- A modern browser for the static web exercises
- Node.js and a local MongoDB instance for `student-grade-mongodb/`
- A React project to run the component in `TODOAPP/`
