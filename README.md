# Student Self Reflection

**In development** · This repository contains the project design and roadmap. Application code will follow.

## A student’s progress over time

A student wants to see how attendance, weekly reflections and instructor feedback relate to one another. This backend design brings those records into a single timeline for a course.

## Proposed design

A course enrolment connects a student to attendance records and reflections. An instructor can respond to a reflection, and the student can revisit that feedback with the original entry.

**Planned stack** — Java, Spring Boot, Spring Data JPA, Hibernate and MySQL.

## Roadmap

- [ ] Define student, instructor, course and enrolment records.
- [ ] Add endpoints for attendance, reflections and dated feedback.
- [ ] Test access rules for students and instructors using fictional classroom data.

## Acceptance test

Enrol two students in the same course. Check that each sees only their own reflection and that an assigned instructor can respond to both.

[Rajat Thakur · Portfolio](https://rajatthakur8669.github.io/)
