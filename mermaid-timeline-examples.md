# 15 Mermaid timeline examples

From the [Mermaid timeline guide](https://markdific.com/guides/mermaid-timeline-examples/). The examples are fictional except example 6. You may copy, change and reuse them, including for commercial work, without attribution.

Open this file in a Markdown app that renders Mermaid to see the diagrams. For the Mermaid Live Editor or an .mmd file, copy only the lines inside a fence.

Tested on 6 December 2026 in Markdific 1.5.0 (Mermaid 11.15.0) and in Mermaid 10.9.6. Example 14 (`timeline TD`) needs Mermaid 11.14.0 or later to draw vertically.

## 1. Product Roadmap Timeline

```mermaid
timeline
    title Product roadmap 2027
    section Q1
        January : Customer interviews
        February : Pricing review : Pilot checklist
        March : Pilot with five teams
    section Q2
        April : Refine onboarding
        May : Public beta
        June : General release
```

## 2. Project Phases Timeline

```mermaid
timeline
    title Website redesign phases
    Discovery : Stakeholder interviews : Analytics review
    Design : Wireframes : Visual design : Usability test
    Build : Page templates : Content migration
    Launch : QA sign-off : Go live
```

## 3. Company History Timeline

```mermaid
timeline
    title Company history
    2018 : Founded by two engineers
    2019 : First paying customer
    2021 : Team grows to 20 people
         : Opens a second office
    2023 : Launches the mobile app
    2025 : Reaches 10,000 customers
```

## 4. Release History Timeline

```mermaid
timeline
    title Release history
    v1.0 (Jan 2026) : First public release
    v1.1 (Mar 2026) : Dark theme : Faster file open
    v1.2 (Jun 2026) : PDF export
    v2.0 (Oct 2026) : Plugin support : New settings screen
```

## 5. Career Timeline for a CV

```mermaid
timeline
    title Career timeline
    2016 to 2018 : Junior developer at a retail startup
    2018 to 2021 : Front-end developer at a travel company
                 : Led the booking app rebuild
    2021 to 2024 : Senior engineer at a payments company
    2024 to now : Engineering manager, team of eight
```

## 6. History of a Technology Timeline

```mermaid
timeline
    title A short history of Markdown
    2004 : John Gruber releases <br> Markdown 1.0.1
    2014 : First CommonMark spec <br> (version 0.5)
    2017 : GitHub publishes the <br> GitHub Flavored Markdown spec
    2022 : GitHub renders Mermaid <br> diagrams in Markdown
```

## 7. Sprint Timeline

```mermaid
timeline
    title Sprint 14
    section Week 1
        Monday : Sprint planning
        Tuesday to Thursday : Build : Code review
        Friday : Mid-sprint check
    section Week 2
        Monday to Wednesday : Build : QA testing
        Thursday : Sprint review and demo
        Friday : Retrospective
```

## 8. Product Launch Timeline

```mermaid
timeline
    title Q3 dashboard launch
    Jul 1 to Jul 12 : Design freeze
    Jul 15 to Aug 23 : Engineering build
    Aug 26 to Sep 6 : Internal beta
    Sep 9 to Sep 14 : Staged rollout
    Sep 15 : General availability
```

## 9. Study Plan Timeline

```mermaid
timeline
    title Eight-week exam study plan
    section Learn
        Week 1 : Chapters 1 to 3
        Week 2 : Chapters 4 to 6 : Make flashcards
        Week 3 : Chapters 7 to 9
    section Practice
        Week 4 : Practice set A
        Week 5 : Practice set B : Review weak topics
        Week 6 : Timed mock exam
    section Review
        Week 7 : Second mock exam
        Week 8 : Light review : Exam day
```

## 10. Event Schedule Timeline

```mermaid
timeline
    title Conference day schedule
    09#58;00 : Registration and coffee
    09#58;30 : Opening keynote
    10#58;30 : Talks in track A : Workshops in track B
    12#58;30 : Lunch
    14#58;00 : Panel discussion
    16#58;00 : Closing remarks
```

## 11. Incident Timeline for a Postmortem

```mermaid
timeline
    title Incident timeline, 4 December 2026 (UTC)
    14.02 : Error rate alert fires
    14.05 : On-call engineer acknowledges
    14.18 : Cause found, expired certificate on the API gateway
    14.31 : New certificate deployed
    14.40 : Error rate back to normal : Incident closed
```

## 12. Onboarding Plan Timeline

```mermaid
timeline
    title New hire onboarding plan
    Day 1 : Laptop and accounts : Team lunch
    Week 1 : Product walkthrough : Meet your onboarding buddy
    Day 30 : First task shipped
    Day 60 : Owns a small feature
    Day 90 : Review with manager
```

## 13. Quarterly Plan Timeline

```mermaid
---
config:
  timeline:
    disableMulticolor: true
---
timeline
    title 2027 plan by quarter
    Q1 : Hire two support staff : Launch the help center
    Q2 : Annual pricing : Partner program
    Q3 : Mobile app beta
    Q4 : Year-end review : 2028 budget
```

## 14. Migration Plan Timeline (Vertical)

```mermaid
timeline TD
    Week 1 : Inventory tables and jobs : Freeze schema changes
    Week 2 : Set up the new cluster : Start replication
    Week 3 : Test reads on the new cluster : Rehearse the cutover
    Week 4 : Cutover on Saturday night : Monitor for 48 hours
    Week 6 : Retire the old cluster
```

## 15. Personal Goals Timeline

```mermaid
---
config:
  theme: base
  themeVariables:
    cScale0: '#cfeff8'
    cScale1: '#fde8a8'
    cScale2: '#d9f2d0'
    cScaleLabel0: '#0f172a'
    cScaleLabel1: '#0f172a'
    cScaleLabel2: '#0f172a'
---
timeline
    title Personal goals for 2027
    section Health
        January to March : Run three times a week
        April to June : Train for a 10 km race
    section Learning
        July to September : Finish a Spanish course
    section Money
        October to December : Build a three-month savings buffer
```

## Project timeline with tasks and dates (Gantt chart)

```mermaid
gantt
    title Website redesign project
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Plan
        Stakeholder interviews :done, interviews, 2027-01-04, 5d
        Requirements sign-off  :milestone, signoff, after interviews, 0d
    section Design
        Wireframes             :active, wires, after signoff, 10d
        Visual design          :visual, after wires, 10d
    section Build
        Page templates         :build, after visual, 15d
        Content migration      :content, after wires, 20d
        Go live                :crit, milestone, after build, 0d
```
