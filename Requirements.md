# Final Project Requirements Specification: Music Review Desktop Application

## 1. Project Overview

Build a Windows desktop application for browsing and reviewing music collections, focused on bands, albums, and tracks, with review management as the core feature set.

The application must be implemented as a WPF desktop application using the MVVM pattern, with a clean project structure that is logically organized by responsibility. The engineer may choose the exact folder and class layout, but the solution should clearly separate concerns and remain maintainable.

The app should use SQLite as the persistence layer. A database may be supplied by the project owner and may be adjusted or extended if justified by the design and requirements.

This project is intended to be a portfolio-quality junior developer capstone, with emphasis on:
- WPF development
- MVVM architecture
- SQLite data access
- business logic and validation
- user experience design
- unit testing
- incremental delivery via multiple reviewable chunks of work

---

## 2. Purpose

The purpose of this project is to demonstrate the ability to:
- model a small domain from requirements
- create a usable desktop UI
- persist data in SQLite
- implement proper separation between UI, view models, and data access
- support real user workflows such as browsing items and managing reviews
- validate business rules
- write tests for core logic
- deliver work in manageable increments rather than in a single monolithic implementation

---

## 3. Target Users

The application is intended for:
- music listeners
- reviewers
- casual music catalog browsing
- users who want to explore albums/tracks and add structured reviews

This is not a production enterprise system. It is a desktop review app with a clean, understandable data model and a user-friendly interface.

---

## 4. Core Functional Requirements

### 4.1 Data Model
The application should work with a music catalog that includes:
- Bands
- Albums
- Tracks
- Reviews

At minimum, the underlying model should support:
- a band has a name and genre
- an album belongs to a band and has a title and release year
- a track belongs to an album and has a title and track number
- a review belongs to either an album or a track
- a review includes a reviewer name, rating, comments, and review date

The engineer may choose whether to keep or refine the schema provided. If schema changes are made, they must be justified and documented during review.

### 4.2 Review Scope
The application must support adding, editing, and deleting reviews for:
- albums
- tracks

Band reviews are not required and should not be the primary review target.

A review should be linked to either:
- an Album
- or a Track

A review should never be associated with both simultaneously unless the implementation explicitly models that case and justifies it. Simpler, cleaner designs are preferred.

### 4.3 Review Fields
Each review must include:
- reviewer name
- rating
- comments
- date

Rating rules:
- rating must be within a valid range
- the agreed valid range should be clearly defined by the implementation
- the app should reject invalid review input with helpful feedback
- empty reviewer name and empty comments should be handled gracefully

### 4.4 Browsing / Display
The user should be able to browse data in a clean UI, including:
- bands
- albums
- tracks
- review records

The exact feature set is initially open to the engineer, but the application should provide enough navigation and inspection to be useful. At a minimum:
- a user can view a list of bands
- a user can view albums for a selected band
- a user can view tracks for a selected album
- a user can view reviews associated with a selected album or track
- the UI should display average ratings and review counts where relevant

### 4.5 Search and Filtering
The app should support basic filtering and searching. At minimum:
- search/filter by band name
- search/filter by album title
- search/filter by track title
- filter by genre or rating threshold if included

The exact search/filter controls are flexible, but the application should feel clear and user-friendly.

### 4.6 Review Management
The app must support:
- adding a new review for an album
- adding a new review for a track
- editing an existing review
- deleting an existing review

Review workflows should be intuitive and should validate user input before saving.

### 4.7 User Experience Expectations
The UI should be easy to navigate and polished enough to feel like a real application. The exact set of screens/features is open-ended, but the app should feel intentionally designed rather than just a data grid on a blank page.

The engineer is expected to implement:
- reasonable layout and spacing
- clear labels
- readable data lists
- usable controls
- clear validation messages
- simple navigation between views

---

## 5. Non-Functional Requirements

### 5.1 WPF Application
The project must be implemented as a WPF desktop application for Windows.

### 5.2 MVVM Pattern
The project must use MVVM, with a clean separation of concerns. The engineer may decide the final structure, but the project structure should reflect:
- Models
- ViewModels
- Views
- Data access / repository / service layer
- Validation logic
- App bootstrap / startup configuration

The application should not scatter database logic directly into the UI code-behind.

### 5.3 Clean Project Structure
The project should be organized cleanly and intentionally. Suggested logical areas include:
- Models
- ViewModels
- Views
- Services
- Repositories
- Data
- Utilities
- Tests

The exact names and folder layout are up to the engineer, but the structure must be understandable and maintainable.

### 5.4 SQLite Persistence
The application must use SQLite for storage.

The engineer may:
- use the supplied database
- modify its schema if justified
- add tables, views, constraints, or seed data if needed

If changes are made, they should be reasoned about, explained, and validated.

### 5.5 Unit Tests
The project must include unit tests.

Test coverage should include, at minimum:
- validation logic
- repository/service data access behavior
- rating constraints
- adding/editing/deleting review behavior
- edge cases such as empty input or invalid IDs

The tests should be automated and runnable in a standard dotnet test flow.

### 5.6 Incremental Delivery
This project must be delivered in multiple logical chunks, not as one giant PR.

The work must be broken into reviewable stages, with each stage representing a coherent piece of functionality and/or architecture.

The engineer should provide regular checkpoints for review and refinement.

---

## 6. Proposed Architecture Expectations

The implementation should be structured in a way that makes sense for a desktop MVVM app, for example:

- Models
  - Band
  - Album
  - Track
  - Review
  - DTOs or summary objects if needed

- ViewModels
  - DashboardViewModel
  - BandListViewModel
  - AlbumListViewModel
  - TrackListViewModel
  - ReviewFormViewModel

- Services / Repositories
  - SQLite data access
  - review operations
  - filtering/searching logic
  - aggregation logic (average ratings, review count, etc.)

- Views
  - main window
  - dashboard
  - band browsing view
  - album browsing view
  - track browsing view
  - review add/edit dialog

The actual structure can vary, but the separation should be meaningful and not merely cosmetic.

---

## 7. Required User Stories

### Story 1: Browse the catalog
As a user, I want to see bands, albums, and tracks so that I can explore music in the app.

### Story 2: See review summaries
As a user, I want to see ratings and review counts so that I can understand the popularity and quality of albums and tracks.

### Story 3: Add an album review
As a user, I want to add a review for an album so that I can record my opinion.

### Story 4: Add a track review
As a user, I want to add a review for a track so that I can rate a specific song.

### Story 5: Edit a review
As a user, I want to edit my review so that I can correct or improve my feedback.

### Story 6: Delete a review
As a user, I want to delete a review so that I can remove outdated or incorrect entries.

### Story 7: Validate input
As a user, I want invalid review data to be rejected clearly so that I do not create broken records.

### Story 8: Search and filter
As a user, I want to search and filter the catalog so that I can find relevant content quickly.

---

## 8. Acceptance Criteria

The project is considered complete when all of the following are true:

- The solution builds successfully
- The WPF app runs without crashing on startup
- The app loads data from SQLite
- The user can browse bands, albums, and tracks
- The user can add, edit, and delete reviews for albums and tracks
- Invalid review inputs are blocked with appropriate validation
- The project uses MVVM structure and separates UI from business/data logic
- Unit tests exist and pass
- The database is usable and correctly modeled
- The app provides a user-friendly experience
- Work was delivered in several reviewable chunks

---

## 9. Database Requirements

### Minimum expectations
- The database should store music catalog data in a normalized way
- The schema should support relationships between bands, albums, tracks, and reviews
- Review data should link to either an album or a track
- Appropriate constraints should be used where practical

### Flexibility
The engineer may:
- adjust the schema
- add lookup tables
- create views for aggregate values
- add constraints for data quality

They must justify any schema change in a reviewable way.

---

## 10. Testing Requirements

The project must include unit tests covering:
- model validation
- review creation validation
- rating bounds
- service/repository logic
- empty/invalid input behavior
- edit and delete review flow
- search/filter logic where implemented

The engineer is expected to write tests that validate the business logic, not just UI wiring.

---

## 11. Deliverable Expectations

The final deliverable should include:
- a working WPF application
- a SQLite database
- seed or sample data
- MVVM architecture
- unit tests
- code that can be reviewed in logical increments

The project should be easy to review by reading the code and understanding the sequence of implementation.

---

## 12. Working Style Requirements

This project should be completed in multiple chunks of work, not as a single massive change.

The engineer should break the work into clear stages, for example:

### Chunk 1: Project setup and architecture
- create solution structure
- establish WPF app
- set up MVVM architecture
- create initial models and base project layout
- review architecture before building features

### Chunk 2: Data layer and database setup
- connect SQLite
- verify schema
- define entities and relationships
- data access layer
- review database design with owner

### Chunk 3: Browsing and catalog UI
- view bands
- view albums
- view tracks
- search/filter controls
- review UI data loading

### Chunk 4: Review CRUD
- add review
- edit review
- delete review
- validation
- review confirmation flow

### Chunk 5: Testing and quality pass
- unit tests
- edge-case testing
- validation cleanup
- app polish and final review

### Chunk 6: Final refinement
- usability review
- bug fixes
- final architecture cleanup
- final project demonstration

Each chunk should be reviewable independently. The expectation is not to submit a single giant pull request.

---

## 13. Review Expectations

The engineer should be prepared to:
- explain design decisions
- justify schema choices
- show how the MVVM structure works
- explain how data flows from the database to the UI
- discuss validation rules and test coverage
- present progress in incremental mini-deliverables

This is part of the learning outcome: the engineering process matters just as much as the final result.

---

## 14. Success Criteria

The project is successful if it demonstrates:
- practical application of WPF and MVVM
- working data persistence with SQLite
- real review workflows for album/track reviews
- assumption-driven design and justification
- meaningful testing
- clean, maintainable code structure
- incremental engineering discipline
