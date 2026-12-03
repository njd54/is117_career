
# IS117 Career Portfolio — Nicholas Duarte

**Student:** Nicholas Duarte  
**Institution:** New Jersey Institute of Technology  
**Course:** IS117  
**Semester:** Fall 2026  

## Portfolio Build — December 2026

This repository contains my career research and professional
portfolio developed for IS117 at the New Jersey Institute
of Technology.

The portfolio builds upon my original research comparing
Forward Deployed Engineering and Backend Development.

My goal is to demonstrate my academic project experience,
technical skills, individual contributions, and professional
career interests through a responsive and accessible portfolio.

## Live Portfolio

| Page | Link |
| --- | --- |
| Layout A — Project-first | [View Layout A](https://njd54.github.io/is117_career/) |
| Layout B — Résumé-first | [View Layout B](https://njd54.github.io/is117_career/layout-b.html) |
| Résumé Draft | [View Résumé](https://njd54.github.io/is117_career/resume.html) |
| Career Research | [View Research](https://njd54.github.io/is117_career/research.html) |

Publication and link verification are pending.

## Build A/B Project Record

[View Build A/B Documentation](docs/build-ab.md)

The Build A/B record documents:

- Portfolio design decisions.
- Differences between the two layouts.
- Individual project contributions.
- Completed and planned project functionality.
- AI assistance.
- Usability and accessibility testing.
- Peer feedback and revisions.
- Final layout selection.

### Layout A — Project-first

Layout A uses horizontal navigation, a prominent
introductory section, and a card-based project layout.

The purpose of this design is to emphasize practical
project experience and individual technical contributions.

Visitors can explore project case studies before reviewing
technical skills and résumé information.

### Layout B — Résumé-first

Layout B uses sidebar navigation, a professional summary,
and a vertical project layout.

The purpose of this design is to emphasize education,
technical qualifications, and résumé accessibility.

Visitors can review professional qualifications before
examining detailed project case studies.

### Layout Comparison

| Feature | Layout A | Layout B |
| --- | --- | --- |
| Navigation | Horizontal header | Vertical sidebar |
| Primary emphasis | Project experience | Résumé and skills |
| Project presentation | Card grid | Vertical list |
| Content hierarchy | Projects first | Qualifications first |
| Color palette | Navy and white | Navy and white |
| Responsive design | Stacked cards | Stacked navigation and content |

Both layouts contain equivalent project information
and will be evaluated using the same usability tasks.

My preliminary preference is Layout A because it
emphasizes practical technical experience.

The final layout selection will be based on usability
testing and actual peer feedback.

## Featured Projects

### UNBOUND — Brand Studio

UNBOUND is a fictional streetwear T-shirt brand
targeting college students interested in individuality
and self-expression.

My individual contributions include:

- Selecting the brand name and target audience.
- Selecting the Rebel archetype and postmodernist design.
- Developing and revising the storefront.
- Researching competing clothing brands.
- Addressing accessibility and color contrast concerns.
- Improving product messaging.
- Managing GitHub branches, issues, and pull requests.

The storefront includes a responsive interface,
product size selection, and demo shopping bag functionality.

**Project evidence:**

- [Repository](https://github.com/njd54/is117-brand-studio)
- [Brand Specification](https://github.com/njd54/is117-brand-studio/blob/main/SPEC.md)
- [Storefront Source Code](https://github.com/njd54/is117-brand-studio/blob/main/public/index.html)
- [Product Messaging Revision](https://github.com/njd54/is117-brand-studio/issues/4)

### CampusFuel — Group Business Research

CampusFuel is a fictional campus café designed to
provide affordable food, coffee, convenient ordering,
and a study-friendly environment for college students.

**Team members:**

- Nicholas Duarte
- Abhinav Anipeddi

My individual contributions include:

- Proposing the CampusFuel business concept.
- Researching Starbucks, Dunkin', and Wawa.
- Examining existing mobile ordering experiences.
- Identifying features relevant to college students.
- Creating individual research documentation.
- Collaborating on the combined group research.

**Completed work:**

- Competitor research.
- Target audience analysis.
- Individual research documentation.
- Collaborative business planning.

**Planned work:**

- Mobile pickup ordering.
- Student discounts.
- Accessible menu information.
- Allergen filters.
- Study-friendly café features.

These planned features are proposed improvements
and are not presented as completed software functionality.

**Project evidence:**

- [Repository](https://github.com/njd54/is117_group_business)
- [Individual Research](https://github.com/njd54/is117_group_business/blob/main/research.md)
- [Collaboration Issue](https://github.com/njd54/is117_group_business/issues/1)
- [Individual Research Commit](https://github.com/njd54/is117_group_business/commit/4228090be62e2b6e78cfe0f2116a9fbacf667378)

### IT490 — Group Event Planner

The Group Event Planner is a collaborative application
that integrates external event data, user accounts,
event recommendations, and social functionality.

My individual contributions include:

- Developing backend functionality using PHP and MySQL.
- Working with RabbitMQ message-based communication.
- Implementing scheduled Ticketmaster API data collection.
- Developing database operations for event synchronization.
- Developing rule-based event recommendations.
- Contributing to saved-event functionality.
- Implementing user registration and friend-request features.
- Troubleshooting Linux services and database connectivity.

The application uses a message-based architecture
that separates the frontend, RabbitMQ broker,
backend services, and database.

**Technologies:**

PHP, MySQL, RabbitMQ, Ticketmaster Discovery API,
Linux, Apache, Git, and GitHub.

**Project evidence:**

- [Team Repository](https://github.com/AlizehHussain/rabbitmqphp_example)

## Technical Skills

### Backend Development

- PHP
- MySQL and SQL
- RabbitMQ
- REST API integration
- Server-side programming
- Database operations
- System integration

### Frontend Development

- HTML5
- CSS3
- JavaScript
- Responsive web design
- Web accessibility

### Tools and Infrastructure

- Git and GitHub
- Linux and Ubuntu
- Apache
- Visual Studio Code
- VMware Workstation
- Networking fundamentals
- Technical troubleshooting

## Professional Profiles

- [GitHub](https://github.com/njd54)
- [LinkedIn](https://www.linkedin.com/in/nicholas-duarte-2028722aa/)
- [Professional Résumé Draft](https://njd54.github.io/is117_career/resume.html)

## Repository Structure

    is117_career/
    ├── index.html
    ├── layout-b.html
    ├── styles.css
    ├── resume.html
    ├── research.html
    ├── README.md
    └── docs/
        ├── research.md
        └── build-ab.md

Additional previously created research and planning
documents are preserved in the repository.

### File Purposes

| File | Purpose |
| --- | --- |
| index.html | Layout A — Project-first portfolio |
| layout-b.html | Layout B — Résumé-first portfolio |
| styles.css | Shared styling and responsive design |
| resume.html | Professional and printable résumé draft |
| research.html | Original career research webpage |
| docs/research.md | Detailed career research documentation |
| docs/build-ab.md | Portfolio comparison and verification record |
| README.md | Repository overview and project documentation |

## Running Locally

Clone the repository:

    git clone https://github.com/njd54/is117_career.git
    cd is117_career

Start a local development server:

    python -m http.server 8000

Open the following pages in a web browser:

- Layout A: http://localhost:8000/index.html
- Layout B: http://localhost:8000/layout-b.html
- Résumé: http://localhost:8000/resume.html
- Career Research: http://localhost:8000/research.html

## Portfolio Testing and Verification

Both layouts will be evaluated using the same tasks
to provide a consistent comparison.

| Usability Task | Layout A | Layout B |
| --- | --- | --- |
| Locate the résumé | Pending | Pending |
| Find the UNBOUND case study | Pending | Pending |
| Find the CampusFuel case study | Pending | Pending |
| Identify individual contributions | Pending | Pending |
| Locate project repository links | Pending | Pending |
| Locate GitHub and LinkedIn profiles | Pending | Pending |
| Switch between portfolio layouts | Pending | Pending |

Additional checks include:

- Desktop and mobile responsiveness.
- Keyboard navigation.
- Visible keyboard focus.
- Skip-to-content functionality.
- Color contrast.
- Heading structure.
- Internal and external links.
- Lighthouse accessibility testing.

Actual testing results, peer feedback, revisions,
and final layout selection will be documented in
[docs/build-ab.md](docs/build-ab.md).

---

# Original Career Research — November 2026

## Project Overview

This repository documents my career research and planning
for my individual IS117 portfolio project at NJIT.

I am comparing Forward Deployed Engineering (FDE) and
Backend Development to understand the responsibilities,
technical skills, and expectations of each career.

My goal is to use original employer job descriptions
to identify which skills I can demonstrate through
coursework and which skills I should continue developing.

Although both careers interest me, I am currently more
interested in backend development because I enjoy working
with databases, APIs, server-side logic, and communication
between application components.

This research will help guide the design and content
of my future professional portfolio.

## Research Question

How do Forward Deployed Engineer and Backend Developer
responsibilities differ, and what evidence from my
existing projects could demonstrate relevant skills
to potential employers?

## Careers Being Compared

### Forward Deployed Engineer (FDE)

Forward Deployed Engineers work with clients to
understand technical problems and develop software
solutions that address specific business needs.

Their responsibilities can include system integration,
software development, client collaboration, deployment,
and troubleshooting.

**Employer researched:** Provectus

**Position:** Associate Forward Deployed Engineer

**Original source:**  
https://jobs.lever.co/provectus/62394851-693e-47fe-a86c-f8d9acf43ec2

**Date checked:** November 11, 2026

The Provectus role emphasizes developing AI-powered
applications, understanding client requirements,
and helping deploy technical solutions.

### Backend Developer

Backend developers work on the systems that support
applications, including APIs, databases, business logic,
security, and server-side performance.

**Employer researched:** Ketryx

**Position:** Backend Engineer

**Original source:**  
https://job-boards.greenhouse.io/ketryx/jobs/5192824008

**Date checked:** November 11, 2026

The Ketryx role emphasizes backend APIs, PostgreSQL
databases, testing, and application reliability.

## Existing Project Evidence

### IS117 — UNBOUND Brand Studio

This project involved creating and improving a
T-shirt brand website using HTML, CSS, and JavaScript.

Relevant experience includes:

- Designing and implementing web interfaces.
- Improving responsive layouts and visual presentation.
- Investigating accessibility and color contrast.
- Using GitHub for version control and peer feedback.

Although this project focuses on frontend development,
it demonstrates my understanding of how users interact
with web applications and how frontend systems support
the overall user experience.

### IT490 — Group Event Planner

This project involves developing an event-planning
application with PHP, MySQL, RabbitMQ, and the
Ticketmaster API.

Relevant backend and system integration experience includes:

- Implementing server-side application logic.
- Working with relational databases.
- Processing messages through RabbitMQ.
- Integrating external API data.
- Debugging application communication and database operations.

This project relates to Backend Development because
it involves database operations, server-side functionality,
and communication between application components.

It also relates to Forward Deployed Engineering because
it involves integrating multiple technologies and
troubleshooting technical problems to build a
functioning application.

However, this project does not currently demonstrate
direct client collaboration or production AI deployment.

## Initial Research Direction

The Forward Deployed Engineer role emphasizes client
collaboration, software integration, AI-powered
applications, and deployment.

The Backend Developer role emphasizes APIs, database
operations, testing, and reliable application behavior.

Both careers require programming, problem-solving,
and an understanding of how software systems communicate.

Based on my research and coursework experience,
I am currently more interested in backend development.

These observations suggest that my portfolio should
demonstrate both my technical backend contributions
and my broader understanding of application development.

This is a proposed portfolio direction, not a claim
that all required professional skills have already
been demonstrated.

## Research-to-Portfolio Decisions

### Decision 1: Highlight Backend Architecture

**Research finding:** The Ketryx Backend Engineer role
emphasizes API development, database operations,
and reliable application behavior.

**Portfolio decision:** Create a technical case study
for my IT490 Event Planner project that explains how
the frontend, RabbitMQ broker, backend, and database
communicate.

**Planned verification:** Review the application code
and confirm that the architecture diagram accurately
represents the implementation.

### Decision 2: Demonstrate System Integration

**Research finding:** The Provectus Forward Deployed
Engineer role emphasizes understanding technical
requirements, integrating software, and developing
practical solutions.

**Portfolio decision:** Explain how my Event Planner
project integrates RabbitMQ, MySQL, PHP, and external
API data.

**Planned verification:** Document a real technical
problem encountered during development, the
troubleshooting process, and the resulting outcome.

### Decision 3: Include User-Facing Project Evidence

**Research finding:** Both engineering careers benefit
from understanding how technical systems support
real applications.

**Portfolio decision:** Include my IS117 UNBOUND
project to demonstrate web interface development,
responsive design, and accessibility improvements.

**Planned verification:** Review the published website,
verify the relevant source code, and confirm that
any screenshots accurately represent the project.

## Research Verification

Research findings will be checked against original
employer postings.

The public documentation distinguishes:

- Employer-stated requirements and responsibilities.
- My interpretations and assumptions.
- Existing project evidence.
- Proposed portfolio improvements.
- Planned checks versus completed verification.

The Provectus job description was available through
indexed employer information, but the complete
original posting could not be independently retrieved
during the research review.

Application availability and work-authorization
requirements remain unverified.

More detailed research findings are available in
[docs/research.md](docs/research.md).

## AI Assistance

### Career Research Assistance

ChatGPT was used to help locate job descriptions,
organize research, compare career responsibilities,
and draft documentation.

I am responsible for checking claims against original
sources, reviewing the content, and verifying the
accuracy of the final work.

### Portfolio Build Assistance

ChatGPT assisted with:

- Brainstorming portfolio layouts.
- Generating HTML and CSS code.
- Organizing project case studies.
- Drafting a professional résumé.
- Structuring portfolio documentation.
- Recommending accessibility improvements.
- Preparing usability testing procedures.

I provided my academic project information,
career interests, GitHub repositories, and
professional profile links.

I delegated the initial portfolio layout design
to ChatGPT and am responsible for reviewing the
generated content, implementing the files,
verifying functionality, and documenting actual
testing results.

The résumé draft is based on academic project
experience and technical coursework.

No employment history, GPA, graduation date,
or professional certifications were invented.

## Project Status

### November 2026 — Career Research

Initial career research comparing Forward Deployed
Engineering and Backend Development was documented.

Original employer sources, research findings,
portfolio decisions, and verification limitations
have been preserved.

### December 2026 — Portfolio Build

- [x] Career research documentation.
- [x] Layout A draft.
- [x] Layout B draft.
- [x] Shared responsive stylesheet draft.
- [x] UNBOUND project case study.
- [x] CampusFuel group project case study.
- [x] IT490 Event Planner case study.
- [x] Professional résumé draft.
- [x] GitHub and LinkedIn links.
- [x] Build A/B documentation draft.
- [ ] Local functionality testing.
- [ ] Desktop and mobile verification.
- [ ] Accessibility testing.
- [ ] External link verification.
- [ ] GitHub Pages publication verification.
- [ ] Peer feedback.
- [ ] Feedback-based revisions and retesting.
- [ ] Final layout selection.
- [ ] Canvas submission.

The full personal career reflection and private
eligibility information will be submitted through
Canvas rather than published here.

## Assignment Documentation

- [Career Research](docs/research.md)
- [Build A/B Project Record](docs/build-ab.md)
- [Portfolio Repository](https://github.com/njd54/is117_career)

---

Nicholas Duarte  
New Jersey Institute of Technology  
IS117 — Fall 2026
