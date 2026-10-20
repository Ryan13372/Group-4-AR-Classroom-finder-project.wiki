# Architecture & Components 

## Context 

This section describes the main components of the AR Classroom Finder and how they work together. 

## Content 

### User Interface: Allows students to search for classrooms and view directions. 

* **Map System:** Displays classroom locations and routes. 

* **AR System:** Shows directions through the user's camera view. 

* **Classroom Database:** Stores classroom numbers and locations. 

## Decisions (if any) 

| Decision | Owner | Date|
| :--- | :--- | :--- |
| Use separate components for searching, mapping, and AR navigation — owner: | Team | *TBD* | 

---


## Next Steps 

- [ ] Confirm the main components with the team **(owner: Team, | Due date: TBD)**. 

- [ ] Plan how the components will work together **(owner: Team, | Due date: TBD)**. 

# Data & Content

## Context

This section describes the data needed to help students find classrooms using the AR Classroom Finder.

---

## Content

### Data Requirements

* **Classroom Information:** Room numbers and building names.
* **Location Data:** Classroom positions and routes.
* **Map Content:** Building layouts and navigation paths.

---

## Decisions

| Decision | Owner | Date |
| :--- | :--- | :--- |
| Store classroom numbers, locations, and building maps for navigation. | Team | *TBD* |

---

## Next Steps

- [ ] Identify the classroom data needed **(Owner: Team | Due: TBD)**
- [ ] Decide how classroom locations will be stored **(Owner: Team | Due: TBD)**

# Risks & Constraints
## Context
- This section describes possible problems and limitations that may arise in the AR Classroom Finder
## Content
- **Accuracy:** Inaccurate location data may lead students to the wrong class
- **Camera Access:** AR requires user to give access to camera
- **Compatibility:** The application may fail on some devices
- **Building Layout:** Without an accurate mapping, the navigation may be challenging
## Decisions (if any)
- Focus on accurate classroom data and compatibility (team, week 5 to 6)
## Next Steps
- Identify more limitations and possible risks (team, week 5 to 6)
- Identify ways to reduce errors in navigation (team, week 5 to 6)

# User Stories & Acceptance Criteria

## Context

This section describes the main features of the **AR Classroom Finder** and what users need to successfully locate their classrooms using augmented reality.

---

## Content

### User Stories

* **Room Search:** As a student, I want to search for a classroom by its room number so that I can find it easily.
* **View Directions:** As a student, I want to view directions to my classroom so that I know where to go.
* **AR Navigation:** As a student, I want to use augmented reality to follow directions on my screen so that I can navigate the building more easily.

---

## Acceptance Criteria

- [ ] Users can search for a classroom using its room number.
- [ ] The application displays directions to the selected classroom.
- [ ] AR directions assist users in following the route to their destination.
- [ ] The application displays classroom locations on an interactive map.

---

## Decisions

| Decision | Owner | Date |
| :--- | :--- | :--- |
| Focus on helping students find classrooms using search, maps, and basic AR directions. | Team | *TBD* |

---

## Next Steps

- [ ] Confirm the main features with the team **(Owner: Team | Due: TBD)**
- [ ] Review and update the user stories and acceptance criteria **(Owner: Team | Due: TBD)**

 