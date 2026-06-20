# McHacks 2023

# Musclee

A web-based workout tracking application developed during a **48-hour hackathon**.

The application allows users to log workouts, store exercise history in a local database, and visualize their progress over time through automatically generated charts.

> **Note:** During the hackathon, our team also spent a significant portion of our time solving the Canadian Centre for Cyber Security / Communications Security Establishment (CSE) CrackMe challenge, which qualified eligible participants for an expedited interview process with the CSE. As a result, development time on this project was substantially less than the full 48 hours.

## Features

- Log workouts by date
- Record exercises, weight, and repetitions
- Store workout history using SQLite
- View previously entered workout data
- Generate progress graphs using Matplotlib
- Web interface built with Flask

## Tech Stack

| Technology | Purpose                |
| ---------- | ---------------------- |
| Python     | Application logic      |
| Flask      | Web framework          |
| SQLite3    | Data storage           |
| Matplotlib | Progress visualization |
| HTML/CSS   | User interface         |

## Running the Project

1. Clone the repository.

```bash
git clone https://github.com/hollow-earth/hackathon2023.git
```

2. Install the required dependencies.

```bash
pip install tkinter numpy matplotlib sqlite3 db_manager
```

3. Launch the Flask application.

```bash
python app.py
```

4. Open your browser and navigate to:

```
http://127.0.0.1:5000
```

## Screenshots
<img width="1919" height="995" alt="Screenshot from 2026-06-20 17-54-49" src="https://github.com/user-attachments/assets/2caaf3a4-72b7-4a88-a9f6-b62adff3e8bd" />
<img width="1920" height="995" alt="Screenshot from 2026-06-20 17-54-30" src="https://github.com/user-attachments/assets/4403a9ed-cbb4-4c88-8d35-41a396bdd485" />
<img width="1919" height="994" alt="Screenshot from 2026-06-20 17-51-06" src="https://github.com/user-attachments/assets/6f10c0f6-1980-463d-8870-2e9aa08af4b0" />

## What We Learned

This project emphasized rapid prototyping under strict time constraints. We focused on implementing a functional end-to-end application rather than polishing the user interface.

Some of the concepts explored include:
- Building a web application with Flask
- Designing a simple SQLite database
- Generating data visualizations with Matplotlib
- Organizing a multi-page web application
- Collaborating in a fast-paced team environment using Git

## Future Improvements
- Muscle heat map
- Improve the user interface and overall styling
- User authentication
- Exercise categories and filtering
- Personal records tracking
- Exercise analytics and trends
