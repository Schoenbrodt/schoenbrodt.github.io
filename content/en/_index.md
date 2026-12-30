---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: Biography
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: experience
    id: experience
    content:
      title: Experience
      # Date format for experience
      #   Refer to https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: Assistant Professor (Tenure Track)
          company: University of Salzburg
          company_url: 'https://www.plus.ac.at/mathematics/department/staff/schoenbrodt-sarah/?lang=en'
          company_logo: Logo_PLUS_new
          location: Salzburg, Austria
          date_start: '2023-11-01'
          date_end: ''
        - title: Postdoctoral researcher and team leader
          company: Karlsruhe Institute of Technology
          company_url: 'https://www.kit.edu/'
          company_logo: Logo_KIT
          location: Karlsruhe, Germany
          date_start: '2022-03-01'
          date_end: '2023-10-31'
          description: Leading a team of 3 PhD students and 1 teacher
          # description: Taught electronic engineering and researched semiconductor physics.
        - title: Research assistant and doctoral student
          company: Karlsruhe Institute of Technology
          company_url: 'https://www.kit.edu/'
          company_logo: Logo_KIT
          location: Karlsruhe, Germany
          date_start: '2019-05-01'
          date_end: '2022-02-23'
        # #  description: Taught electronic engineering and researched semiconductor physics.
        - title: Research assistant
          company: RWTH Aachen University
          company_logo: RWTH_Logo_3
          company_url: 'https://www.rwth-aachen.de/'
         # company_logo: org-x
          location: Aachen, Germany
          date_start: '2018-05-01'
          date_end: '2019-04-30'
          # description: Taught electronic engineering and researched semiconductor physics.
    design:
      columns: '2'
  - block: markdown
    id: experience-more
    content:
      title: ""
      text: |
        <details class="cv-more">
          <summary>Earlier positions (5)</summary>
          <div class="cv-row">
            <div class="cv-when">02–07/2017</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Teacher</span>
                <span class="cv-meta"><a href="https://www.einhard-gymnasium.de/">Einhard-Gymnasium Aachen</a>, Germany</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">08–12/2016</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Exchange semester</span>
                <span class="cv-meta"><a href="https://www.unam.mx/">Universidad Nacional Autónoma de México</a>, Mexico City</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">09–10/2015</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">School internship</span>
                <span class="cv-meta"><a href="https://www.humboldt.ed.cr/?lang=de">Colegio Humboldt</a>, San José, Costa Rica</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">04–07/2014</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">School internship</span>
                <span class="cv-meta"><a href="https://www.aachener-gesamt.schule/">4. Aachener Gesamtschule</a>, Aachen, Germany</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">03–04/2014</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">School internship</span>
                <span class="cv-meta"><a href="https://www.dsm.edu.uy/de/">Deutsche Schule Montevideo</a>, Montevideo, Uruguay</span>
              </li>
            </ul>
          </div>
        </details>
    design:
      columns: '2'
  - block: collection
    id: news
    content:
      title: News
      subtitle: ''
      text: ''
      # Page type to display. E.g. post, talk, publication...
      page_type: post
      # Choose how many pages you would like to display (0 = all pages)
      count: 3
      # Filter on criteria
      filters:
        author: ""
        category: ""
        tag: ""
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ""
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
    design:
      # Choose a layout view
      view: compact # date-title-summary
      # Reduce spacing
      spacing:
        padding: ['60px', '0', '60px', '0']
  - block: collection
    id: publications
    content:
      title: Recent Publications
      text: |-
        {{% callout note %}}
        Quickly discover relevant content by [filtering publications](./publication/).
        {{% /callout %}}
      filters:
        folders:
          - publication
        exclude_featured: true
    design:
      columns: '2'
      view: citation
  - block: collection
    id: talks
    content:
      title: Recent & Upcoming Talks
      filters:
        folders:
          - event
    design:
      columns: '2'
      view: compact
  - block: markdown
    id: service
    content:
      title: "Academic Service"
      subtitle: Roles, conferences, editorial work, and reviewing
      text: |
        <h2>Roles and Committees</h2>
        <div class="cv-row">
          <div class="cv-when">Since 2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Co-leader, Thematic Working Group on Probability and Statistics Education</span>
              <span class="cv-meta">CERME</span>
            </li>
            <li>
              <span class="cv-title">Member of the scientific advisory board</span>
              <span class="cv-meta">Project “Die Zukunft des MINT-Lernens KI”, Deutsche Telekom Stiftung</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Since 2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Member of the planning committee</span>
              <span class="cv-meta"><a href="https://www.nationalacademies.org/projects/PGA-NETWORKS-25-02">International Practices in K-12 Mathematics Education</a>, U.S. National Academies of Sciences, Engineering, and Medicine</span>
            </li>
            <li>
              <span class="cv-title">Head of the research cluster <a href="https://www.plus.ac.at/soe/forschung/ai-und-data-literacy-in-schule-und-hochschule/">“AI and Data Literacy in Schools and Higher Education”</a></span>
              <span class="cv-meta">School of Education, Salzburg University (with A. Bathke)</span>
            </li>
            <li>
              <span class="cv-title">Substitute member of the ethics committee and the Faculty Council</span>
              <span class="cv-meta">Salzburg University</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Since 2024</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Head of <a href="https://www.cammp.online/">CAMMP</a> Salzburg</span>
              <span class="cv-meta">Mathematical modeling for high-school students, Salzburg University</span>
            </li>
            <li>
              <span class="cv-title">Member of the advisory board of <a href="https://ditact.ac.at/">ditact</a></span>
              <span class="cv-meta">IT course program by women for women, Salzburg</span>
            </li>
            <li>
              <span class="cv-title">Member of the Department Council of Mathematics</span>
              <span class="cv-meta">Salzburg University</span>
            </li>
          </ul>
        </div>
        <h2>Conference Organization</h2>
        <div class="cv-row">
          <div class="cv-when">2027</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title"><a href="https://aideasymposium.github.io/">2nd Symposium on Integrating AI and Data Science into Education Across Disciplines (AIDEA)</a></span>
              <span class="cv-meta">Co-chair, KTH Stockholm, February 2027</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Minisymposium “Data Science Education im Mathematikunterricht: Wege und Perspektiven”</span>
              <span class="cv-meta">GDM Annual Conference (with K. Binder and D. Frischemeier)</span>
            </li>
            <li>
              <span class="cv-title">Section “Modern Teaching and Didactics”</span>
              <span class="cv-meta">GAMM Annual Meeting (with M. Frank)</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Minisymposium “Verankerung von Data Science im Unterricht: Wege und Perspektiven”</span>
              <span class="cv-meta">GDM Annual Conference, Saarbrücken (with D. Frischemeier and S. Podworny)</span>
            </li>
            <li>
              <span class="cv-title"><a href="https://aidea2025.github.io/">Symposium on Integrating AI and Data Science into School Education Across Disciplines (AIDEA)</a></span>
              <span class="cv-meta">Initiator and organizer, Salzburg (with S. Podworny)</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2023</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Workshop on the Implementation of Advanced Mathematics in Teaching (IAMIT)</span>
              <span class="cv-meta">Karlsruhe (with M. Bracke and L. R. Siero Gonzalez)</span>
            </li>
          </ul>
        </div>
        <h2>Editorial Work</h2>
        <div class="cv-row">
          <div class="cv-when">Since 2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Mathematik im Unterricht</span>
              <span class="cv-meta">Series, Salzburg University</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Proceedings of the 1st Symposium on Integrating AI and Data Science into School Education Across Disciplines</span>
              <span class="cv-meta">With S. Podworny</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2024</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">mathematik lehren, issue 244</span>
              <span class="cv-meta">Special issue on AI (with R. Biehler)</span>
            </li>
          </ul>
        </div>
        <h2>Reviewing</h2>
        <div class="cv-row">
          <div class="cv-when">Journals</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Research in Mathematics Education · ZDM · The Mathematics Enthusiast · Mathematica Didactica</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Books</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">ICME Books</span>
            </li>
          </ul>
        </div>
    design:
      columns: '2'
  - block: markdown # https://wowchemy.com/blocks/markdown/
    id: teaching
    content:
        title: Teaching
        subtitle: Courses and supervised students
        text: |
          <h2>University Teaching</h2>
          <div class="cv-row">
            <div class="cv-when">Winter 2026/27</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Introduction to didactics for mathematics</span>
                <span class="cv-meta">Lecture with exercises · Salzburg University</span>
              </li>
              <li>
                <span class="cv-title">Didactics seminar</span>
                <span class="cv-meta">Salzburg University</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">Summer 2025</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Introduction to didactics for mathematics I</span>
                <span class="cv-meta">Lecture · Salzburg University</span>
              </li>
              <li>
                <span class="cv-title">Subject-Specific Didactics Project – Current Topics in Mathematics Education</span>
                <span class="cv-meta">Seminar · Salzburg University</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">Winter 2024/25</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Introduction to didactics for mathematics II</span>
                <span class="cv-meta">Lecture · Salzburg University</span>
              </li>
              <li>
                <span class="cv-title">Didactics seminar</span>
                <span class="cv-meta">Salzburg University</span>
              </li>
            </ul>
          </div>
          <details class="cv-more">
            <summary>Earlier courses (2014–2024)</summary>
            <div class="cv-row">
              <div class="cv-when">Summer 2024</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Introduction to didactics for mathematics I</span>
                  <span class="cv-meta">Lecture · Salzburg University</span>
                </li>
                <li>
                  <span class="cv-title">Introduction to didactics for mathematics II</span>
                  <span class="cv-meta">Lecture · Salzburg University</span>
                </li>
                <li>
                  <span class="cv-title">Master's thesis (M.Ed.) Seminar for Mathematics</span>
                  <span class="cv-meta">Salzburg University</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">Winter 2023/24</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Master's thesis (M.Ed.) Seminar for Mathematics</span>
                  <span class="cv-meta">Salzburg University</span>
                </li>
                <li>
                  <span class="cv-title">Didactics seminar</span>
                  <span class="cv-meta">Salzburg University</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">Summer 2023</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Fundamentals of Artificial Intelligence and its Application in all School Subjects</span>
                  <span class="cv-meta">Seminar · KIT</span>
                </li>
                <li>
                  <span class="cv-title">Data Analysis and Big Data</span>
                  <span class="cv-meta">Seminar · Hochschule Biberach</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">Winter 2022/23</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Fundamentals of Artificial Intelligence and its Application in all School Subjects</span>
                  <span class="cv-meta">Seminar · University of Konstanz</span>
                </li>
                <li>
                  <span class="cv-title">Digital-Based Learning Contexts in Mathematics Education</span>
                  <span class="cv-meta">Seminar · KIT</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">Winter 21/22</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Fundamentals of Artificial Intelligence and its Application in All School Subjects</span>
                  <span class="cv-meta">Block seminar · University of Konstanz</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">Winter 19/20, Summer 20, Winter 20/21</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Individual Subject-Specific Didactics Project</span>
                  <span class="cv-meta">Seminar · Karlsruhe Institute of Technology (KIT)</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">Summer 2018 and 2019</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Excursion Week on Mathematical Modeling (CAMMP week Pro)</span>
                  <span class="cv-meta">Seminar for students in the B.Sc./M.Sc. Mathematics, Simulation Science, and CES programs, RWTH Aachen University</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">Winter 2014/15</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Tutor for Higher Mathematics I</span>
                  <span class="cv-meta">RWTH Aachen University</span>
                </li>
              </ul>
            </div>
          </details>
          <h2>Supervised Theses</h2>
          <div class="cv-row">
            <div class="cv-when">ongoing</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Intelligent Tutoring Systems for Fostering Mathematical Modeling Competence</span>
                <span class="cv-meta">Master’s Thesis, University of Salzburg · A. F.</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2025</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Promoting Critical Statistical Literacy: Fairness in Data-Driven Decision-Making Systems</span>
                <span class="cv-meta">Master’s Thesis, University of Salzburg · S. U.</span>
              </li>
              <li>
                <span class="cv-title">The "Scary Subject" Math – Is Math Anxiety a Real Problem in Upper Austria’s Schools?</span>
                <span class="cv-meta">Master’s Thesis, University of Salzburg · A. E.</span>
              </li>
            </ul>
          </div>
          <details class="cv-more">
            <summary>Earlier theses (9)</summary>
            <div class="cv-row">
              <div class="cv-when">2024</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">AI Education in Mathematics Teaching – Development and Testing of a Teaching Unit on k-Nearest Neighbors Classification</span>
                  <span class="cv-meta">Master’s Thesis, University of Salzburg · M. P.</span>
                </li>
                <li>
                  <span class="cv-title">Promoting Epistemic Agency – Computational Essays in Computer-Supported Mathematical Modeling Weeks</span>
                  <span class="cv-meta">Master’s Thesis, University of Salzburg · T. L.</span>
                </li>
                <li>
                  <span class="cv-title">Classification Problems and Machine Learning in Lower Secondary Education</span>
                  <span class="cv-meta">Master’s Thesis, University of Salzburg · L. Q.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2023</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Recommender Systems and Artificial Intelligence – Development and Evaluation of an Interdisciplinary Learning Module on the Topic of AI in the Media Industry</span>
                  <span class="cv-meta">Master's Thesis · R. M.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2022</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Optimization of Wind Turbines as a Topic for Interdisciplinary Computer-Aided Modeling Projects</span>
                  <span class="cv-meta">Bachelor's Thesis, KIT · S. D.</span>
                </li>
                <li>
                  <span class="cv-title">Activity Recognition on Smartphones – Development of Teaching Material for Computer-Aided Mathematical Modeling Projects</span>
                  <span class="cv-meta">Master's Thesis, KIT · K. H.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2021</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Recommendation Systems Based on Neighborhood Methods – Mathematical-Subject Discussion and Development of Digital Learning Material for the Netflix Challenge for Secondary Level II Students</span>
                  <span class="cv-meta">Bachelor's Thesis, KIT · L. R.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2020</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Development of Teaching Material on Solar Energy within an Interdisciplinary Mathematical Modeling Project</span>
                  <span class="cv-meta">Bachelor's Thesis, KIT · K. H.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2019</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Machine Learning - Automatic Image Recognition with Mathematics?! A Teaching-Learning Module in the Context of a Mathematical Modeling Day for Upper Secondary Students</span>
                  <span class="cv-meta">Master's Thesis, RWTH Aachen · L. S.</span>
                </li>
              </ul>
            </div>
          </details>
    design:
      columns: '2'

  - block: markdown # https://wowchemy.com/blocks/markdown/
    id: outreach
    content:
      title: Outreach
      subtitle: Teacher Trainings and School Projects
      text: |
        <h2>Teacher Training and Professional Development</h2>
        <div class="cv-row">
          <div class="cv-when">2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Education about AI and Data Science in Mathematics Teaching</span>
              <span class="cv-meta">Workshop at the University of Education Upper Austria, Linz, Austria, November 2026</span>
              <details class="cv-abs"><summary style="cursor: pointer;">Abstract</summary>The workshop offers insight into the mathematical foundations of AI systems and ways of including AI as a topic in mathematics teaching. After a general introduction, tested teaching and learning materials for lower secondary (from grade 8) and upper secondary level are presented. In several hands-on phases, participants explore the materials and develop concepts for using them in class.</details>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">AI as a Topic for Mathematics Teaching</span>
              <span class="cv-meta">Organization of the teacher training program at the Mathe-Cup day, including a talk, Salzburg, Austria, April 2025</span>
            </li>
            <li>
              <span class="cv-title">Education about AI in Mathematics Teaching</span>
              <span class="cv-meta">Two one-day teacher trainings at the invitation of the Deutschschweizerische Mathematikkommission (German-Swiss Mathematics Commission) and ETH, Zürich, Switzerland, March 2025</span>
            </li>
            <li>
              <span class="cv-title">Using Mathematics to Build a General Understanding of Artificial Intelligence</span>
              <span class="cv-meta">Talk at the Day of Mathematics for teachers in Swabia, University of Augsburg, Germany, March 2025</span>
            </li>
          </ul>
        </div>
        <details class="cv-more">
          <summary>Teacher training 2018–2024 (19)</summary>
          <div class="cv-row">
            <div class="cv-when">2024</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">AI Education in Mathematics Education</span>
                <span class="cv-meta">Workshop on the 34th Swiss Day of Mathematics and Teaching 2024, Zürich, Switzerland, September 2024</span>
              </li>
              <li>
                <span class="cv-title">AI as a Topic in Mathematics Teaching</span>
                <span class="cv-meta">Workshop at the ISTRON Teachers Day 2024, Frankfurt, Germany, September 2024</span>
              </li>
              <li>
                <span class="cv-title">AI Education in Mathematics Education</span>
                <span class="cv-meta">Talk and Workshop on the Austrian Day of Mathematics Education 2024, Linz, Austria, September 2024</span>
              </li>
              <li>
                <span class="cv-title">Education with and about AI in the classroom</span>
                <span class="cv-meta">Two Workshops on the Day of Digital Teaching, Salzburg, Austria, June 2024</span>
              </li>
              <li>
                <span class="cv-title">Opening the Blackbox - A commonly understandable insight into the fundamentals of AI for all subjects</span>
                <span class="cv-meta">Workshop for teachers at BHAK /BHAS 1, Salzburg, May 2024</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2023</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Exploring Modern Applications of Mathematics through Computer-Aided Materials</span>
                <span class="cv-meta">Workshop at the Teachers Day of the ISTRON Conference, Vienna, September 2023</span>
              </li>
              <li>
                <span class="cv-title">Opening the Blackbox - A commonly understandable insight into the fundamentals of AI for all subjects</span>
                <span class="cv-meta">Invited presentation as part of the teacher training series "Opportunities &amp; Risks of the Digital Transformation" by ZSL and ZLB, Karlsruhe, June 2023</span>
              </li>
              <li>
                <span class="cv-title">Mathematical Modeling and Data Science</span>
                <span class="cv-meta">(multi-day) Training for participating teachers at CAMMP week, Belgium, June 2023</span>
              </li>
              <li>
                <span class="cv-title">Exploring modern applications computer-aided</span>
                <span class="cv-meta">Workshop at the Digital Mathematical Tools Conference, Karlsruhe, March 2023</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2022</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Fundamentals of AI and Its Application in All Subjects</span>
                <span class="cv-meta">Justus Liebig University Giessen, invited workshop (6 hours) for (prospective) teachers, online, November 2022</span>
              </li>
              <li>
                <span class="cv-title">Digital learning materials for AI and Data Science in mathematics education</span>
                <span class="cv-meta">Workshop at the Teachers Day of the ISTRON Conference, Karlsruhe, November 2022</span>
              </li>
              <li>
                <span class="cv-title">Opportunities for Machine Learning in Mathematics Education</span>
                <span class="cv-meta">Teacher Training by invitation from the Department of Education and Sports of the City of Munich, Munich, September 2022</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2018–2021</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Invited Workshop for prospective teachers in the seminar on "Applied Mathematics Education"</span>
                <span class="cv-meta">TU Darmstadt, online, June 2021</span>
              </li>
              <li>
                <span class="cv-title">Materials for Computer-Aided Solar Energy Research with high-school students</span>
                <span class="cv-meta">Teacher Training as part of the STEM Congress, online, November 2020</span>
              </li>
              <li>
                <span class="cv-title">Workshop for Teacher Education Students in the Seminar on "Digital Tools for Mathematics Education"</span>
                <span class="cv-meta">KIT, online, July 2020</span>
              </li>
              <li>
                <span class="cv-title">Invited Workshop for prospective teachers in the Seminar on "Application and Modeling"</span>
                <span class="cv-meta">RWTH Aachen, online, June 2020</span>
              </li>
              <li>
                <span class="cv-title">Invited Workshop for prospective teachers in the Seminar on "Application and Modeling"</span>
                <span class="cv-meta">RWTH Aachen, Aachen, November 2019</span>
              </li>
              <li>
                <span class="cv-title">Solar Energy research with high-school students in the context of a computer-aided project day</span>
                <span class="cv-meta">Presentation at the Teachers Day of the ISTRON Conference, Berlin, September 2019</span>
              </li>
              <li>
                <span class="cv-title">Opportunities for Machine Learning in Mathematics Education</span>
                <span class="cv-meta">Presentation at the Teachers Day of the ISTRON Conference, Würzburg, October 2018</span>
              </li>
            </ul>
          </div>
        </details>
        <h2>School Projects</h2>
        <div class="cv-row">
          <div class="cv-when">Since 2020</div>
          <ul class="cv-list">
            <li>Design and implementation of workshops on AI as part of <a href="https://ki-macht-schule.de/">KI macht Schule</a>, Germany and Austria</li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Since 2014</div>
          <ul class="cv-list">
            <li>Organization, design, and supervision of numerous mathematical modeling days for high-school students (<a href="https://www.cammp.online/116.php">CAMMP day</a>, RWTH Aachen and KIT)</li>
          </ul>
        </div>
        <details class="cv-more">
          <summary>More projects (5)</summary>
          <div class="cv-row">
            <div class="cv-when">09–12/2022</div>
            <ul class="cv-list">
              <li>Design and implementation of the project course <a href="https://www.scc.kit.edu/forschung/16168.php">Girls Do STEM - solving real problems with math and AI</a>, Karlsruhe</li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">Summer 2021</div>
            <ul class="cv-list">
              <li>Design and Implementation of the <a href="https://www.scc.kit.edu/forschung/14727.php">Introductory Course Mathematics for high-school students</a> at KIT</li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">10/2019</div>
            <ul class="cv-list">
              <li>Design and implementation of mathematical modeling days at the Autonomous University of Baja California, Tijuana, Mexico</li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2019–2023</div>
            <ul class="cv-list">
              <li>Organization and supervision of various mathematical modeling weeks for high-school students (<a href="https://www.cammp.online/21.php">CAMMP week</a>)</li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2017</div>
            <ul class="cv-list">
              <li>Substitute teacher at Einhard Gymnasium Aachen</li>
            </ul>
          </div>
        </details>
        <div class="cv-logos">
          <div style="display: flex; justify-content: center; gap: 30px; margin-bottom: 20px;"><a href="https://www.cammp.online/" style="width: 45%; text-align: center;"><img alt="CAMMP logo" src="/images/cammp.png" style="max-width: 100%; height: auto;"/></a><a href="https://ki-macht-schule.de/" style="width: 40%; text-align: center;"><img alt="KImS Logo" src="/images/kims2.svg" style="max-width: 100%; height: auto;"/></a></div>
        </div>
    design:
      columns: '2'
  # - block: accomplishments
  #   content:
  #     # Note: `&shy;` is used to add a 'soft' hyphen in a long heading.
  #     title: 'Accomplish&shy;ments'
  #     subtitle:
  #     # Date format: https://wowchemy.com/docs/customization/#date-format
  #     date_format: Jan 2006
  #     # Accomplishments.
  #     #   Add/remove as many `item` blocks below as you like.
  #     #   `title`, `organization`, and `date_start` are the required parameters.
  #     #   Leave other parameters empty if not required.
  #     #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
  #     items:
  #       - certificate_url: https://www.coursera.org
  #         date_end: ''
  #         date_start: '2021-01-25'
  #         description: ''
  #         organization: Coursera
  #         organization_url: https://www.coursera.org
  #         title: Neural Networks and Deep Learning
  #         url: ''
  #       - certificate_url: https://www.edx.org
  #         date_end: ''
  #         date_start: '2021-01-01'
  #         description: Formulated informed blockchain models, hypotheses, and use cases.
  #         organization: edX
  #         organization_url: https://www.edx.org
  #         title: Blockchain Fundamentals
  #         url: https://www.edx.org/professional-certificate/uc-berkeleyx-blockchain-fundamentals
  #       - certificate_url: https://www.datacamp.com
  #         date_end: '2020-12-21'
  #         date_start: '2020-07-01'
  #         description: ''
  #         organization: DataCamp
  #         organization_url: https://www.datacamp.com
  #         title: 'Object-Oriented Programming in R'
  #         url: ''
  #   design:
  #     columns: '2'
  # - block: tag_cloud
  #   content:
  #     title: Popular Topics
  #   design:
  #     columns: '2'
  # - block: contact
  #   id: contact
  #   content:
  #     title: Contact
  #     subtitle:
  #     text: |-
  #       Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam mi diam, venenatis ut magna et, vehicula efficitur enim.
      # Contact (add or remove contact options as necessary)
   #   email: test@example.org
   #   phone: 888 888 88 88
   #   appointment_url: 'https://calendly.com'
   #   address:
   #     street: 450 Serra Mall
   #     city: Stanford
   #     region: CA
   #     postcode: '94305'
   #     country: United States
   #     country_code: US
   #   directions: Enter Building 1 and take the stairs to Office 200 on Floor 2
   #   office_hours:
   #     - 'Monday 10:00 to 13:00'
   #     - 'Wednesday 09:00 to 10:00'
   #   contact_links:
    #    - icon: twitter
    #      icon_pack: fab
    #      name: DM Me
    #      link: 'https://twitter.com/Twitter'
    #    - icon: skype
    #      icon_pack: fab
    #      name: Skype Me
    #      link: 'skype:echo123?call'
    #    - icon: video
    #      icon_pack: fas
    #      name: Zoom Me
    #      link: 'https://zoom.com'
      # Automatically link email and phone or display as text?
    #  autolink: true
      # Email form provider
    #  form:
    #    provider: netlify
    #    formspree:
    #      id:
    #    netlify:
          # Enable CAPTCHA challenge to reduce spam?
    #      captcha: false
    design:
      columns: '2'
  - block: markdown
    id: awards
    content:
      title: Awards and Scholarships
      text:   
            <ul>
            <li><b>Idea contest within the framework of the Civic Innovation Platform of the Federal Ministry of Labour and Social Affairs,</b> Award for the  idea "AI Teaching Platform" in cooperation with  KI macht Schule  and KIT, 2023</li>
            <li><b>Springer BestMasters,</b> Award for an outstanding master's thesis, 2018</li>
            <li><b>Brigitte Gilles Prize of RWTH Aachen University,</b> Prize for promoting female students in the STEM field within the CAMMP student laboratory, 2018</li>
            <li><b>Schöneborn Prize of RWTH Aachen University,</b> Prize for the best completion in Bachelor of Education in Chemistry, 2016</li>
            <li><b>Dean’s List of RWTH Aachen University,</b> Award for outstanding academic achievements (top 5% of each year's cohort), 2013–2018</li>
            <li><b>Westfälischer Arbeitgeberverband Scholarship,</b> Support for gifted students in STEM subjects, 2013–2017</li>
            <li><b>Foundation of German Business Scholarship,</b> Support for gifted students based on exceptional academic performance and extracurricular engagement, 2012–2018</li>
            </ul>
    design:
      columns: '2'
---
