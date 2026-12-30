---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: Über mich
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: experience
    id: experience
    content:
      title: Erfahrung
      # Date format for experience
      #   Refer to https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: Assistenzprofessorin für Didaktik der Mathematik (Tenure Track)
          company: Universität Salzburg
          company_url: 'https://www.plus.ac.at/mathematik/fachbereich/team/schoenbrodt-sarah/'
          company_logo: Logo_PLUS_new
          location: Salzburg, Österreich
          date_start: '2023-11-01'
          date_end: ''
        - title: Postdoktorandin und Teamleitung
          company: Karlsruher Institut für Technologie
          company_url: 'https://www.kit.edu/'
          company_logo: Logo_KIT
          location: Karlsruhe, Deutschland
          date_start: '2022-03-01'
          date_end: '2023-10-31'
          description: Leitung eines Teams aus 3 Promovierenden und 1 Lehrkraft
          # description: Taught electronic engineering and researched semiconductor physics. 
          #* Forschung im Bereich Mathematikdidaktik und KI-Bildung
        - title: Wissenschaftliche Mitarbeiterin und Doktorandin
          company: Karlsruher Institut für Technologie
          company_url: 'https://www.kit.edu/'
          company_logo: Logo_KIT
          location: Karlsruhe, Deutschland
          date_start: '2019-05-01'
          date_end: '2022-02-23'
        # #  description: Taught electronic engineering and researched semiconductor physics.
        - title: Wissenschaftliche Mitarbeiterin
          company: RWTH Aachen, Lehrstuhl II für Mathematik 
          company_url: 'https://www.rwth-aachen.de/'
          company_logo: RWTH_Logo_3
          location: Aachen, Deutschland
          date_start: '2018-05-01'
          date_end: '2019-04-30'
    design:
      columns: '2'
  - block: markdown
    id: experience-more
    content:
      title: ""
      text: |
        <details class="cv-more">
          <summary>Frühere Stationen (5)</summary>
          <div class="cv-row">
            <div class="cv-when">02–07/2017</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Vertretungslehrkraft</span>
                <span class="cv-meta"><a href="https://www.einhard-gymnasium.de/">Einhard-Gymnasium Aachen</a></span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">08–12/2016</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Auslandssemester</span>
                <span class="cv-meta"><a href="https://www.unam.mx/">Universidad Nacional Autónoma de México</a>, Mexiko-Stadt</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">09–10/2015</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Schulpraktikum</span>
                <span class="cv-meta"><a href="https://www.humboldt.ed.cr/?lang=de">Colegio Humboldt</a>, San José, Costa Rica</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">04–07/2014</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Schulpraktikum</span>
                <span class="cv-meta"><a href="https://www.aachener-gesamt.schule/">4. Aachener Gesamtschule</a>, Aachen</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">03–04/2014</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Schulpraktikum</span>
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
      title: Publikationen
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
      title: Vorträge
      filters:
        folders:
          - event
    design:
      columns: '2'
      view: compact
  - block: markdown
    id: service
    content:
      title: "Wissen&shy;schaftliches Engagement"
      subtitle: Rollen, Tagungen, Herausgeberschaften und Gutachten
      text: |
        <h2>Rollen und Gremien</h2>
        <div class="cv-row">
          <div class="cv-when">Seit 2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Co-Leader der Thematic Working Group on Probability and Statistics Education</span>
              <span class="cv-meta">CERME</span>
            </li>
            <li>
              <span class="cv-title">Mitglied des wissenschaftlichen Beirats</span>
              <span class="cv-meta">Projekt „Die Zukunft des MINT-Lernens KI“, Deutsche Telekom Stiftung</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Seit 2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Mitglied des Planungskomitees</span>
              <span class="cv-meta"><a href="https://www.nationalacademies.org/projects/PGA-NETWORKS-25-02">International Practices in K-12 Mathematics Education</a>, U.S. National Academies of Sciences, Engineering, and Medicine</span>
            </li>
            <li>
              <span class="cv-title">Leitung der Forschungswabe <a href="https://www.plus.ac.at/soe/forschung/ai-und-data-literacy-in-schule-und-hochschule/">„Förderung von AI und Data Literacy in Schule und Hochschule“</a></span>
              <span class="cv-meta">School of Education, Universität Salzburg (mit A. Bathke)</span>
            </li>
            <li>
              <span class="cv-title">Ersatzmitglied im Ethikrat und im Fakultätsrat</span>
              <span class="cv-meta">Universität Salzburg</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Seit 2024</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Leitung des Standorts <a href="https://www.cammp.online/">CAMMP</a> Salzburg</span>
              <span class="cv-meta">Mathematische Modellierung für Schüler:innen, Universität Salzburg</span>
            </li>
            <li>
              <span class="cv-title">Mitglied des Beirats der <a href="https://ditact.ac.at/">ditact</a></span>
              <span class="cv-meta">IT-Kursprogramm von Frauen für Frauen, Salzburg</span>
            </li>
            <li>
              <span class="cv-title">Mitglied des Fachbereichsrats Mathematik</span>
              <span class="cv-meta">Universität Salzburg</span>
            </li>
          </ul>
        </div>
        <h2>Tagungsorganisation</h2>
        <div class="cv-row">
          <div class="cv-when">2027</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title"><a href="https://aideasymposium.github.io/">2nd Symposium on Integrating AI and Data Science into Education Across Disciplines (AIDEA)</a></span>
              <span class="cv-meta">Co-Chair, KTH Stockholm, Februar 2027</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Minisymposium „Data Science Education im Mathematikunterricht: Wege und Perspektiven“</span>
              <span class="cv-meta">GDM-Jahrestagung (mit K. Binder und D. Frischemeier)</span>
            </li>
            <li>
              <span class="cv-title">Sektion „Modern Teaching and Didactics“</span>
              <span class="cv-meta">GAMM-Jahrestagung (mit M. Frank)</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Minisymposium „Verankerung von Data Science im Unterricht: Wege und Perspektiven“</span>
              <span class="cv-meta">GDM-Jahrestagung, Saarbrücken (mit D. Frischemeier und S. Podworny)</span>
            </li>
            <li>
              <span class="cv-title"><a href="https://aidea2025.github.io/">Symposium on Integrating AI and Data Science into School Education Across Disciplines (AIDEA)</a></span>
              <span class="cv-meta">Initiierung und Ausrichtung, Salzburg (mit S. Podworny)</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2023</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Workshop on the Implementation of Advanced Mathematics in Teaching (IAMIT)</span>
              <span class="cv-meta">Karlsruhe (mit M. Bracke und L. R. Siero Gonzalez)</span>
            </li>
          </ul>
        </div>
        <h2>Herausgeberschaften</h2>
        <div class="cv-row">
          <div class="cv-when">Seit 2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Mathematik im Unterricht</span>
              <span class="cv-meta">Reihe, Universität Salzburg</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Proceedings of the 1st Symposium on Integrating AI and Data Science into School Education Across Disciplines</span>
              <span class="cv-meta">Mit S. Podworny</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2024</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">mathematik lehren, Heft 244</span>
              <span class="cv-meta">Themenschwerpunkt KI (mit R. Biehler)</span>
            </li>
          </ul>
        </div>
        <h2>Gutachtertätigkeiten</h2>
        <div class="cv-row">
          <div class="cv-when">Zeitschriften</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Research in Mathematics Education · ZDM · The Mathematics Enthusiast · Mathematica Didactica</span>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Bücher</div>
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
        title: Lehre
        subtitle: Lehrveranstaltungen und betreute Abschlussarbeiten
        text: |
          <h2>Universitäre Lehre</h2>
          <div class="cv-row">
            <div class="cv-when">WiSe 26/27</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Einführung in die Mathematikdidaktik</span>
                <span class="cv-meta">Übung mit Vorlesung · Universität Salzburg</span>
              </li>
              <li>
                <span class="cv-title">Fachdidaktisches Seminar</span>
                <span class="cv-meta">Universität Salzburg</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">SoSe 25</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Einführung in die Mathematikdidaktik I</span>
                <span class="cv-meta">Vorlesung · Universität Salzburg</span>
              </li>
              <li>
                <span class="cv-title">Fachdidaktisches Projekt: Aktuelle Themen der Didaktik der Mathematik</span>
                <span class="cv-meta">Seminar · Universität Salzburg</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">WiSe 24/25</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Einführung in die Mathematikdidaktik II</span>
                <span class="cv-meta">Vorlesung · Universität Salzburg</span>
              </li>
              <li>
                <span class="cv-title">Fachdidaktisches Seminar</span>
                <span class="cv-meta">Universität Salzburg</span>
              </li>
            </ul>
          </div>
          <details class="cv-more">
            <summary>Frühere Lehrveranstaltungen (2014–2024)</summary>
            <div class="cv-row">
              <div class="cv-when">SoSe 24</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Einführung in die Mathematikdidaktik I</span>
                  <span class="cv-meta">Vorlesung · Universität Salzburg</span>
                </li>
                <li>
                  <span class="cv-title">Einführung in die Mathematikdidaktik II</span>
                  <span class="cv-meta">Vorlesung · Universität Salzburg</span>
                </li>
                <li>
                  <span class="cv-title">Seminar zur Masterarbeit für Lehramt Mathematik</span>
                  <span class="cv-meta">Universität Salzburg</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">WiSe 23/24</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Seminar zur Masterarbeit für Lehramt Mathematik</span>
                  <span class="cv-meta">Universität Salzburg</span>
                </li>
                <li>
                  <span class="cv-title">Fachdidaktisches Seminar</span>
                  <span class="cv-meta">Universität Salzburg</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">SoSe 23</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Grundlagen Künstlicher Intelligenz und ihre Anwendung in allen Schulfächern</span>
                  <span class="cv-meta">Blockseminar · KIT</span>
                </li>
                <li>
                  <span class="cv-title">Datenanalyse und Big Data</span>
                  <span class="cv-meta">Blockseminar · Hochschule Biberach</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">WiSe 22/23</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Grundlagen Künstlicher Intelligenz und ihre Anwendung in allen Schulfächern</span>
                  <span class="cv-meta">Blockseminar · Universität Konstanz</span>
                </li>
                <li>
                  <span class="cv-title">Digitalbasierte Lernkontexte des Mathematikunterrichts</span>
                  <span class="cv-meta">Seminar · KIT</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">WiSe 21/22</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Grundlagen Künstlicher Intelligenz und ihre Anwendung in allen Schulfächern</span>
                  <span class="cv-meta">Blockseminar · Universität Konstanz</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">WiSe 19/20, SoSe 20, WiSe 20/21</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Individuelles Fachdidaktikprojekt</span>
                  <span class="cv-meta">Seminar · KIT</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">SoSe 2018 und SoSe 2019</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Exkursionswoche zur mathematischen Modellierung (CAMMP week Pro)</span>
                  <span class="cv-meta">Seminar für Studierende im B.Sc./M.Sc. Mathematik, Simulation Science und CES, RWTH Aachen</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">WiSe 14/15</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Tutorin für Höhere Mathematik I</span>
                  <span class="cv-meta">RWTH Aachen</span>
                </li>
              </ul>
            </div>
          </details>
          <h2>Betreute Abschlussarbeiten</h2>
          <div class="cv-row">
            <div class="cv-when">laufend</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Intelligente Tutorensysteme zur Förderung von mathematischer Modellierungskompetenz</span>
                <span class="cv-meta">Masterarbeit, Universität Salzburg · A. F.</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2025</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Förderung von Critical Statistical Literacy: Fairness in datengetriebenen Entscheidungssystemen</span>
                <span class="cv-meta">Masterarbeit, Universität Salzburg · S. U.</span>
              </li>
              <li>
                <span class="cv-title">Angstfach Mathe – Ist Mathematikangst an Oberösterreichs Schulen ein reales Problem?</span>
                <span class="cv-meta">Masterarbeit, Universität Salzburg · A. E.</span>
              </li>
            </ul>
          </div>
          <details class="cv-more">
            <summary>Frühere Abschlussarbeiten (9)</summary>
            <div class="cv-row">
              <div class="cv-when">2024</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">KI-Bildung im Mathematikunterricht – Entwicklung und Erprobung einer Unterrichtseinheit zur k-Nächste-Nachbarn-Klassifikation</span>
                  <span class="cv-meta">Masterarbeit, Universität Salzburg · M. P.</span>
                </li>
                <li>
                  <span class="cv-title">Förderung von Epistemic Agency – Computational Essays in computergestützten mathematischen Modellierungswochen</span>
                  <span class="cv-meta">Masterarbeit, Universität Salzburg · T. L.</span>
                </li>
                <li>
                  <span class="cv-title">Klassifizierungsprobleme und maschinelles Lernen in der Sekundarstufe I</span>
                  <span class="cv-meta">Masterarbeit, Universität Salzburg · L. Q.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2023</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Empfehlungssysteme und KI – Entwicklung und Erprobung eines interdisziplinären Lernmoduls zum Thema KI in der Medienbranche</span>
                  <span class="cv-meta">Masterarbeit, KIT · R. M.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2022</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Optimierung von Windkraftwerken als Thema interdisziplinärer, computergestützter Modellierungsprojekte</span>
                  <span class="cv-meta">Bachelorarbeit, KIT · S. D.</span>
                </li>
                <li>
                  <span class="cv-title">Aktivitätserkennung auf dem Smartphone – Entwicklung von Unterrichtsmaterial für computergestützte mathematische Modellierungsprojekte</span>
                  <span class="cv-meta">Masterarbeit, KIT. Ausgezeichnet durch den Lehramtspreis der Konferenz der mathematischen Fachbereiche (KMatHF), s. <a href="https://www.degruyter.com/document/doi/10.1515/dmvm-2024-0050/html">DMV-Bericht</a> · K. H.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2021</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Empfehlungssysteme basierend auf Nachbarschaftsmethoden – mathematisch-fachliche Diskussion und Entwicklung digitalen Lernmaterials zur Netflix Challenge für Schüler*innen der Sekundarstufe II</span>
                  <span class="cv-meta">Bachelorarbeit, KIT · L. R.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2020</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Entwicklung von Unterrichtsmaterial zum Thema Solarenergie im Rahmen eines interdisziplinären mathematischen Modellierungsprojektes</span>
                  <span class="cv-meta">Bachelorarbeit, KIT · K. H.</span>
                </li>
              </ul>
            </div>
            <div class="cv-row">
              <div class="cv-when">2019</div>
              <ul class="cv-list">
                <li>
                  <span class="cv-title">Machine Learning - automatische Bilderkennung mit Mathematik?! Ein Lehr-Lern-Modul im Rahmen eines mathematischen Modellierungstages für Schülerinnen und Schüler der Sekundarstufe II</span>
                  <span class="cv-meta">Masterarbeit, RWTH Aachen · L. S.</span>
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
      subtitle: Lehrkräftefortbildungen und Schulprojekte
      text: |
        <h2>Aus- und Fortbildung von Lehrkräften</h2>
        <div class="cv-row">
          <div class="cv-when">2026</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">Bildung über KI und Data Science im Mathematikunterricht</span>
              <span class="cv-meta">Workshop an der PH Oberösterreich, Linz, November 2026</span>
              <details class="cv-abs"><summary style="cursor: pointer;">Abstract</summary>Der Workshop liefert einen Einblick in die mathematischen Hintergründe von KI-Systemen und Möglichkeiten der Einbindung von KI als Thema in den Mathematikunterricht. Nach einer allgemeinen Einführung werden erprobte Lehr-Lern-Materialien für die Sek. I (ab Schulstufe 8) und II vorgestellt. In verschiedenen Praxisphasen werden die Materialien erkundet und Konzepte für die unterrichtliche Umsetzung erarbeitet.</details>
            </li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">2025</div>
          <ul class="cv-list">
            <li>
              <span class="cv-title">KI als Thema für den Mathematikunterricht</span>
              <span class="cv-meta">Organisation des Lehrerfortbildungsprogramms am Tag des Mathe-Cups inkl. Vortrag, Salzburg, April 2025</span>
            </li>
            <li>
              <span class="cv-title">Bildung über KI im Mathematikunterricht</span>
              <span class="cv-meta">Zwei eintägige Fortbildungen auf Einladung der Deutschschweizerischen Mathematikkommission und der ETH, Zürich, März 2025</span>
            </li>
            <li>
              <span class="cv-title">Mit Mathematik zu einem allgemeinbildenden Verständnis von Künstlicher Intelligenz</span>
              <span class="cv-meta">Vortrag auf dem Tag der Mathematik für Lehrkräfte in Schwaben, Universität Augsburg, März 2025</span>
            </li>
          </ul>
        </div>
        <details class="cv-more">
          <summary>Fortbildungen 2018–2024 (19)</summary>
          <div class="cv-row">
            <div class="cv-when">2024</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">KI-Bildung im Mathematikunterricht</span>
                <span class="cv-meta">Eingeladener Workshop auf dem <a href="https://math.ch/TMU2024/">34. Schweizerischen Tag über Mathematik und Unterricht 2024</a>, Zürich, September 2024</span>
              </li>
              <li>
                <span class="cv-title">KI als Thema im Mathematikunterricht</span>
                <span class="cv-meta">Workshop auf dem ISTRON-Lehrertag 2024, Frankfurt, September 2024</span>
              </li>
              <li>
                <span class="cv-title">KI-Bildung im Mathematikunterricht</span>
                <span class="cv-meta">Eingeladener Vortrag und Workshop auf dem Tag des Mathematikunterrichts 2024, Linz, September 2024</span>
              </li>
              <li>
                <span class="cv-title">Bildung mit und über KI im Unterricht</span>
                <span class="cv-meta">Zwei Workshops auf dem Tag des Digitalen Lernens, Salzburg, Juni 2024</span>
              </li>
              <li>
                <span class="cv-title">Opening the Blackbox - Ein allgemeinverständlicher Einblick in die Grundlagen der KI für alle Schulfächer</span>
                <span class="cv-meta">Workshop für die BHAK /BHAS 1, Salzburg, Mai 2024</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2023</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Moderne Anwendungen der Mathematik computergestützt erarbeiten</span>
                <span class="cv-meta">Workshop auf dem Lehrkräftetag der ISTRON-Herbsttagung, Wien, September 2023</span>
              </li>
              <li>
                <span class="cv-title">Opening the Blackbox - Ein allgemeinverständlicher Einblick in die Grundlagen der KI für alle Schulfächer</span>
                <span class="cv-meta">Eingeladener Vortrag im Rahmen der Fortbildungsreihe Chancen &amp; Risiken der digitalen Transformation von ZSL und ZLB, Karlsruhe, Juni 2023</span>
              </li>
              <li>
                <span class="cv-title">Mathematische Modellierung und Data Science</span>
                <span class="cv-meta">(mehrtägige) Fortbildung für teilnehmende Lehrkräfte der CAMMP week, Belgien, Juni 2023</span>
              </li>
              <li>
                <span class="cv-title">Moderne Anwendungen computergestützt erarbeiten</span>
                <span class="cv-meta">Workshop auf der Digitale Mathematische Werkzeuge-Tagung, Karlsruhe, März 2023</span>
              </li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2018–2022</div>
            <ul class="cv-list">
              <li>
                <span class="cv-title">Grundlagen der KI und ihre Anwendung in allen Schulfächern</span>
                <span class="cv-meta">Justus-Liebig-Universität Gießen, eingeladener Workshop (6-stündig) für (angehende) Lehrkräfte, online, November 2022</span>
              </li>
              <li>
                <span class="cv-title">Digitales Lernmaterial zu KI und Data Science für den Mathematikunterricht</span>
                <span class="cv-meta">Workshop auf dem Lehrkräftetag der ISTRON-Herbsttagung, Karlsruhe, November 2022</span>
              </li>
              <li>
                <span class="cv-title">Chancen für Machine Learning im Mathematikunterricht</span>
                <span class="cv-meta">Lehrerfortbildung auf Einladung des Referats für Bildung und Sport der Landeshauptstadt München, München, September 2022</span>
              </li>
              <li>
                <span class="cv-title">Eingeladener Workshop für Lehramtsstudierende im Seminar Anwendungsorientierter Mathematikunterricht</span>
                <span class="cv-meta">TU Darmstadt, online, Juni 2021</span>
              </li>
              <li>
                <span class="cv-title">Material für computergestützte Solarenergieforschung mit Schüler/innen</span>
                <span class="cv-meta">Lehrerfortbildung im Rahmen des MINT-Kongress, online, November 2020</span>
              </li>
              <li>
                <span class="cv-title">Workshop für Lehramtsstudierende im Seminar Digitale Werkzeuge für den Mathematikunterricht</span>
                <span class="cv-meta">KIT, online, Juli 2020</span>
              </li>
              <li>
                <span class="cv-title">Eingeladener Workshop für Lehramtsstudierende im Seminar Anwendung und Modellierung</span>
                <span class="cv-meta">RWTH Aachen, online, Juni 2020</span>
              </li>
              <li>
                <span class="cv-title">Eingeladener Workshop für Lehramtsstudierende im Seminar Anwendung und Modellierung</span>
                <span class="cv-meta">RWTH Aachen, Aachen, November 2019</span>
              </li>
              <li>
                <span class="cv-title">Solarenergieforschung mit Schüler/innen im Rahmen eines computergestützten Projekttages (Sek I/II)</span>
                <span class="cv-meta">Vortrag auf dem Lehrkräftetag der ISTRON-Herbsttagung, Berlin, September 2019</span>
              </li>
              <li>
                <span class="cv-title">Chancen für Machine Learning im Mathematikunterricht (Sek. II)</span>
                <span class="cv-meta">Vortrag auf dem Lehrkräftetag der ISTRON-Herbsttagung, Würzburg, Oktober 2018</span>
              </li>
            </ul>
          </div>
        </details>
        <h2>Schulprojekte (Auswahl)</h2>
        <div class="cv-row">
          <div class="cv-when">Seit 2020</div>
          <ul class="cv-list">
            <li>Gestaltung und Durchführung von Workshops zu KI im Rahmen von <a href="https://ki-macht-schule.de/">KI macht Schule</a>, Deutschland und Österreich</li>
          </ul>
        </div>
        <div class="cv-row">
          <div class="cv-when">Seit 2014</div>
          <ul class="cv-list">
            <li>Organisation, Gestaltung und Betreuung zahlreicher mathematischer Modellierungstage für Schüler:innen (<a href="https://www.cammp.online/116.php">CAMMP day</a>, Aachen, Karlsruhe und Salzburg)</li>
          </ul>
        </div>
        <details class="cv-more">
          <summary>Weitere Projekte (5)</summary>
          <div class="cv-row">
            <div class="cv-when">09-12/2022</div>
            <ul class="cv-list">
              <li>Gestaltung und Durchführung des Projektkurses <a href="https://www.scc.kit.edu/forschung/16168.php">Mädels machen MI(NT) - Mit Mathe und KI reale Probleme lösen</a>, Karlsruhe</li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">SoSe 21</div>
            <ul class="cv-list">
              <li>Gestaltung und Durchführung des <a href="https://www.scc.kit.edu/forschung/14727.php">Schnupperkurses Mathematik des KIT</a></li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">10/2019</div>
            <ul class="cv-list">
              <li>Gestaltung und Durchführung von mathematischen Modellierungstagen an der Autonomous University of Baja California, Tijuana, Mexiko</li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2019-2023</div>
            <ul class="cv-list">
              <li>Organisation und Betreuung von mathematischen Modellierungswochen für Schüler:innen (<a href="https://www.cammp.online/21.php">CAMMP week</a>)</li>
            </ul>
          </div>
          <div class="cv-row">
            <div class="cv-when">2017</div>
            <ul class="cv-list">
              <li>Vertretungslehrkraft am Einhard-Gymnasium Aachen</li>
            </ul>
          </div>
        </details>
        <div class="cv-logos">
          <div style="display: flex; justify-content: center; gap: 30px; margin-bottom: 20px;"><a href="https://www.cammp.online/" style="width: 45%; text-align: center;"><img alt="CAMMP logo" src="/images/cammp.png" style="max-width: 100%; height: auto;"/></a><a href="https://ki-macht-schule.de/" style="width: 45%; text-align: center;"><img alt="KImS Logo" src="/images/kims2.svg" style="max-width: 90%; height: auto;"/></a></div>
        </div>
    design:
      columns: '2'
  - block: markdown
    id: awards
    content:
      title: Preise, Aus­zeichnungen und Stipendien
      text:   <ul> 
              <li><b>Ideenwettbewerb im Rahmen der Civic Innovation Plattform des Bundesministeriums für Arbeit und Soziales,</b> Auszeichnung der Idee „KI-Lehrplattform“ in Kooperation der Initiative KI macht Schule und des KIT, 2023</li>
              <li><b>Springer BestMasters,</b> Auszeichnung für eine herausragende Masterarbeit, 2018</li>
              <li><b>Brigitte Gilles Preis der RWTH Aachen,</b>  Preis für die Förderung von Schülerinnen im MINT-Bereich im Rahmen des Schülerlabors CAMMP, 2018</li>
              <li><b>Schöneborn Preis der RWTH Aachen,</b> Preis für den besten Abschluss im Bachelor Lehramt Chemie, 2016</li>
              <li><b>Dean’s List der RWTH Aachen,</b> Auszeichnung für herausragende Studienleistungen (top 5% des  Jahrgangs), 2013–2018</li>
              <li><b>Stipendium des Westfälischen Arbeitgeberverbands,</b> Förderung begabter Studierender in MINT-Fächern, 2013–2017 </li>
              <li><b>Stipendium der Stiftung der deutschen Wirtschaft,</b> Förderung begabter Studierender basierend auf herausragenden Studienleistungen und extracurricularem Engagement, 2012–2018</li>
              </ul>
    design:
      columns: '2'
---
