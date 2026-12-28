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
          description: |2-
            Tätigkeiten beinhalten:
            * Lehre im Lehramt Mathematik
            * Forschung im Bereich Mathematikdidaktik und KI-Bildung
            * Beirat der Ditact
            * Leitung Schüler:innenprogramm CAMMP Salzburg
            * Mitglied der Ethikkommission, des Fachbereichsrats und des Fakultätsrats
        - title: PostDoc und Nachwuchsgruppenleiterin
          company: Karlsruher Institut für Technologie
          company_url: 'https://www.kit.edu/'
          company_logo: Logo_KIT
          location: Karlsruhe, Deutschland
          date_start: '2022-02-24'
          date_end: '2023-10-31'
          description: |2-
            Tätigkeiten beinhalten:
            * Leitung eines Teams aus Doktoranden und Lehrkräften
            * Workshops zur mathematischen Modellierung für Schüler:innen
            * Forschung im Bereich Mathematikdidaktik und KI-Bildung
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
        - title: Vertretungslehrkraft
          company: Einhard Gymnasium Aachen
          company_url: https://www.einhard-gymnasium.de/
          location: Aachen, Deutschland
          date_start: '2017-02-01'
          date_end: '2017-09-30'
        - title: Auslandssemester
          company: Universidad Nacional Autónoma de México
          company_url: 'https://www.unam.mx/'
          # company_logo: Escudo-UNAM-escalable
          location: Mexico City
          date_start: '2016-08-01'
          date_end: '2017-01-30'
        - title: Praktikum am Colegio Humboldt
          company: Colegio Humboldt 
          company_url: https://www.humboldt.ed.cr/?lang=de
          location: San José, Costa Rica
          date_start: '2014-09-01'
          date_end: '2014-10-15'
        - title: Praktikum an der 4. Aachener Gesamtschule
          company: Vierte Aachener Gesamtschule
          company_url: https://www.aachener-gesamt.schule/
          location: Aachen, Germany
          date_start: '2014-04-01'
          date_end: '2014-07-15'
        - title: Praktikum an der Deutschen Schule Montevideo
          company: Deutsche Schule Montevideo
          company_url: https://www.dsm.edu.uy/de/
          location: Montevideo, Uruguay
          date_start: '2014-03-01'
          date_end: '2014-04-01'
         # description: |2-
          #    Responsibilities include:
              #* Analysing
              #* Modelling
              #* Deploying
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
      count: 5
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
        padding: [0, 0, 0, 0]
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
              <li><b>Abiturpreise von DMV und GDCh</b> für herausragende Leistungen in Mathematik und Chemie, 2012</li> 
              </ul>
    design:
      columns: '2'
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
  - block: markdown # https://wowchemy.com/blocks/markdown/
    id: teaching
    content:
        title: Lehre
        subtitle: Lehrveranstaltungen und betreute Abschlussarbeiten
        text: |
            <h2>Universitäre Lehre</h2>
              <h3>WiSe 26/27</h3>
              <ul>
              <li>Übung mit Vorlesung <i>Einführung in die Mathematikdidaktik</i>, Universität Salzburg</li>
              <li><i>Fachdidaktisches Seminar</i>, Universität Salzburg</li>
              </ul>
              <h3>SoSe 25</h3>
              <ul>
              <li>Vorlesung <i>Einführung in die Mathematikdidaktik I</i>, Universität Salzburg</li>
              <li><i>Seminar Fachdidaktisches Projekt: Aktuelle Themen der Didaktik der Mathematik</i>, Universität Salzburg</li>
              </ul>
              <h3>WiSe 24/25</h3>
              <ul>
              <li>Vorlesung <i>Einführung in die Mathematikdidaktik II</i>, Universität Salzburg</li>
              <li><i>Fachdidaktisches Seminar</i>, Universität Salzburg</li>
              </ul>
              <h3>SoSe 24</h3>
              <ul>
              <li>Vorlesung <i>Einführung in die Mathematikdidaktik I</i>, Universität Salzburg</li>
              <li>Vorlesung <i>Einführung in die Mathematikdidaktik II</i>, Universität Salzburg</li>
              <li><i>Seminar zur Masterarbeit für Lehramt Mathematik</i>, Universität Salzburg</li>
              </ul>
              <h3>WiSe 23/24</h3>
              <ul>
              <li><i>Seminar zur Masterarbeit für Lehramt Mathematik</i>, Universität Salzburg</li>
              <li><i>Fachdidaktisches Seminar</i>, Universität Salzburg</li>
              </ul>
              <h3>SoSe 23</h3>
              <ul> 
              <li>Blockseminar <i>Grundlagen Künstlicher Intelligenz und ihre Anwendung in allen Schulfächern</i>, KIT</li>
              <li>Blockseminar <i>Datenanalyse und Big Data</i>, Hochschule Biberach </li>
              </ul>
               <h3>WiSe 22/23</h3>
               <ul> <li>Blockseminar <i>Grundlagen Künstlicher Intelligenz und ihre Anwendung in allen Schulfächern</i>, Universität Konstanz</li>
                <li>Seminar <i>Digitalbasierte Lernkontexte des Mathematikunterrichts</i>, KIT </li>
               </ul>
              <details>
              <summary style="font-size: 1.3em; font-weight: bold; cursor: pointer;">2014–2021</summary>
               <ul>
                <li><b>WiSe 21/22</b> Blockseminar <i>Grundlagen Künstlicher Intelligenz und ihre Anwendung in allen Schulfächern</i>, Universität Konstanz</li>
                <li><b>WiSe 19/20, SoSe 20, WiSe 20/21</b> Seminar <i>Individuelles Fachdidaktikprojekt</i>, KIT</li>
                 <li><b>SoSe 2018 und SoSe 2019</b> <i>Exkursionswoche zur mathematischen Modellierung (CAMMP week Pro)</i>, Seminar für Studierende im B.Sc./M.Sc. Mathematik, Simulation Science und CES, RWTH Aachen</li>
                <li><b>WiSe 14/15</b> Tutorin für Höhere Mathematik I, RWTH Aachen</li>      
               </ul>
              </details>
              <h2>Betreute Abschlussarbeiten</h2>
              <ul>
              <li>S. U. (laufend). Förderung von Critical Statistical Literacy: Fairness in datengetriebenen Entscheidungssystemen</li>
              <li>A.F. (laufend). Intelligente Tutorensysteme zur Förderung von mathematischer Modellierungskompetenz, Masterarbeit, Universität Salzburg</li>
              <li>T.L. (2025). Förderung von Epistemic Agency -- Computational Essays in computergestützten mathematischen Modellierungswochen, Masterarbeit, Universität Salzburg</li>
              <li>M.P. (2025). KI-Bildung im Mathematikunterricht -- Entwicklung und Erprobung einer Unterrichtseinheit zur k-Nächste-Nachbarn-Klassifikation, Masterarbeit, Universität Salzburg</li>
              <li>A.E. (2025). Angstfach Mathe -- Ist Mathematikangst an Oberösterreichs Schulen ein reales Problem?, Masterarbeit, Universität Salzburg</li>
              <li>L.Q. (2025). Klassifizierungsprobleme und maschinelles Lernen in der Sekundarstufe I, Masterarbeit, Universität Salzburg</li>
              <li>S.D. (2023). Optimierung von Windkraftwerken als Thema interdisziplinärer, computergestützter Modellierungsprojekte, Bachelorarbeit, KIT.  </li>
               <li>R.M. (2023). Empfehlungssysteme und KI – Entwicklung und Erprobung eines interdisziplinären Lernmoduls zum Thema KI in der Medienbranche, Masterarbeit, KIT.</li>
               <li>K.H. (2022). Aktivitätserkennung auf dem Smartphone – Entwicklung von Unterrichtsmaterial für computergestützte mathematische Modellierungsprojekte, Masterarbeit, KIT. Ausgezeichnet durch den Lehramtspreis der Konferenz der mathematischen Fachbereiche (KMatHF), s. <a href="https://www.degruyter.com/document/doi/10.1515/dmvm-2024-0050/html">DMV-Bericht</a>
               </li>
               <li>L.R. (2021). Empfehlungssysteme basierend auf Nachbarschaftsmethoden – mathematisch-fachliche Diskussion und Entwicklung digitalen Lernmaterials zur Netflix Challenge für Schüler*innen der Sekundarstufe II, Bachelorarbeit, KIT. </li>
               <li>K.H. (2020).  Entwicklung von Unterrichtsmaterial zum Thema Solarenergie im Rahmen eines interdisziplinären mathematischen Modellierungsprojektes, Bachelorarbeit, KIT.</li>
               <li>L.S. (2019). Machine Learning - automatische Bilderkennung mit Mathematik?! Ein Lehr-Lern-Modul im Rahmen eines mathematischen Modellierungstages für Schülerinnen und Schüler der Sekundarstufe II, Masterarbeit, RWTH Aachen.</li>
               </ul>
    design:
      columns: '2'
  - block: markdown # https://wowchemy.com/blocks/markdown/
    id: outreach
    content:
      title: Outreach
      subtitle: Lehrkräftefortbildungen und Schulprojekte
      text: |
        <h2>Aus- und Fortbildung von Lehrkräften</h2>
        <h3>2026</h3>
        <ul>
          <li><b>Bildung über KI und Data Science im Mathematikunterricht,</b> Workshop an der PH Oberösterreich, Linz, November 2026
            <details><summary style="cursor: pointer;">Abstract</summary>Der Workshop liefert einen Einblick in die mathematischen Hintergründe von KI-Systemen und Möglichkeiten der Einbindung von KI als Thema in den Mathematikunterricht. Nach einer allgemeinen Einführung werden erprobte Lehr-Lern-Materialien für die Sek. I (ab Schulstufe 8) und II vorgestellt. In verschiedenen Praxisphasen werden die Materialien erkundet und Konzepte für die unterrichtliche Umsetzung erarbeitet.</details>
          </li>
        </ul>
        <h3>2025</h3> 
        <ul>
          <li><b>KI als Thema für den Mathematikunterricht</b>, Organisation des Lehrerfortbildungsprogramms am Tag des Mathe-Cups inkl. Vortrag, Salzburg, April 2025</li>
          <li><b>Bildung über KI im Mathematikunterricht,</b> zwei eintägige Fortbildungen auf Einladung der Deutschschweizerischen Mathematikkommission und der ETH, Zürich, März 2025</li>
          <li><b>Mit Mathematik zu einem allgemeinbildenden Verständnis von Künstlicher Intelligenz,</b>  Vortrag auf dem Tag der Mathematik für Lehrkräfte in Schwaben, Universität Augsburg, März 2025</li>
        </ul>
        <h3>2024</h3> 
        <ul>
          <li><b>KI-Bildung im Mathematikunterricht,</b> eingeladener Workshop auf dem <a href="https://math.ch/TMU2024/">34. Schweizerischen Tag über Mathematik und Unterricht 2024</a>, Zürich, September 2024</li>
          <li><b>KI als Thema im Mathematikunterricht,</b>  Workshop auf dem ISTRON-Lehrertag 2024, Frankfurt, September 2024</li>
          <li><b>KI-Bildung im Mathematikunterricht,</b> eingeladener Vortrag und Workshop auf dem Tag des Mathematikunterrichts 2024, Linz, September 2024</li>
          <li><b>Bildung mit und über KI im Unterricht,</b> zwei Workshops auf dem Tag des Digitalen Lernens, Salzburg, Juni 2024</li>
          <li><b>Opening the Blackbox - Ein allgemeinverständlicher Einblick in die Grundlagen der KI für alle Schulfächer,</b> Workshop für die BHAK /BHAS 1, Salzburg, Mai 2024</li>
        </ul>
              <h3>2023</h3> 
               <ul>
               <li><b>Moderne Anwendungen der Mathematik computergestützt erarbeiten,</b> Workshop auf dem Lehrkräftetag der ISTRON-Herbsttagung, Wien, September 2023</li>
               <li><b>Opening the Blackbox - Ein allgemeinverständlicher Einblick in die Grundlagen der KI für alle Schulfächer,</b> eingeladener Vortrag im Rahmen der Fortbildungsreihe Chancen & Risiken der digitalen Transformation von ZSL und ZLB, Karlsruhe, Juni 2023</li>
               <li><b>Mathematische Modellierung und Data Science,</b> (mehrtägige) Fortbildung für teilnehmende Lehrkräfte der CAMMP week, Belgien, Juni 2023 </li>
               <li><b>Moderne Anwendungen computergestützt erarbeiten,</b> Workshop auf der Digitale Mathematische Werkzeuge-Tagung, Karlsruhe, März 2023</li>
               </ul>
              <body>
          <details>
              <summary style="font-size: 1.3em; font-weight: bold; cursor: pointer;">2018–2022</summary>
                <ul>
               <li><b>Grundlagen der KI und ihre Anwendung in allen Schulfächern,</b> Justus-Liebig-Universität Gießen, eingeladener Workshop (6-stündig) für (angehende) Lehrkräfte, online, November 2022</li>
               <li><b>Digitales Lernmaterial zu KI und Data Science für den Mathematikunterricht,</b> Workshop auf dem Lehrkräftetag der ISTRON-Herbsttagung, Karlsruhe, November 2022</li>
               <li><b>Chancen für Machine Learning im Mathematikunterricht,</b>  Lehrerfortbildung auf Einladung des Referats für Bildung und Sport der Landeshauptstadt München, München, September 2022</li>
               <li>Eingeladener Workshop für Lehramtsstudierende im Seminar Anwendungsorientierter Mathematikunterricht, TU Darmstadt, online, Juni 2021</li>
               <li><b>Material für computergestützte Solarenergieforschung mit Schüler/innen,</b> Lehrerfortbildung im Rahmen des MINT-Kongress, online, November 2020 </li>
               <li>Workshop für Lehramtsstudierende im Seminar Digitale Werkzeuge für den Mathematikunterricht, KIT, online, Juli 2020</li>
               <li>Eingeladener Workshop für Lehramtsstudierende im Seminar Anwendung und Modellierung, RWTH Aachen, online, Juni 2020</li>
                <li>Eingeladener Workshop für Lehramtsstudierende im Seminar Anwendung und Modellierung, RWTH Aachen, Aachen, November 2019</li>
               <li><b>Solarenergieforschung mit Schüler/innen im Rahmen eines computergestützten Projekttages (Sek I/II),</b> Vortrag auf dem Lehrkräftetag der ISTRON-Herbsttagung, Berlin, September 2019</li>
               <li><b>Chancen für Machine Learning im Mathematikunterricht (Sek. II),</b> Vortrag auf dem Lehrkräftetag der ISTRON-Herbsttagung, Würzburg, Oktober 2018  </li>
               </ul>
          </details>
              </body>
              </html>
               <h2>Schulprojekte (Auswahl)</h2>
               <ul>
               <li><b>09-12/2022:</b> Gestaltung und Durchführung des Projektkurses <a href="https://www.scc.kit.edu/forschung/16168.php">Mädels machen MI(NT) - Mit Mathe und KI reale Probleme lösen</a>, Karlsruhe</li>
               <li><b>SoSe 21:</b> Gestaltung und Durchführung des <a href="https://www.scc.kit.edu/forschung/14727.php">Schnupperkurses Mathematik des KIT</a> </li>
              <li><b>Seit 2020:</b> Gestaltung und Durchführung von Workshops zu KI im Rahmen von <a href="https://ki-macht-schule.de/">KI macht Schule</a>, Deutschland und Österreich</li>
               <li><b>10/2019:</b> Gestaltung und Durchführung von mathematischen Modellierungstagen an der Autonomous University of Baja California, Tijuana, Mexiko</li>
               <li><b>2019-2023:</b> Organisation und Betreuung von mathematischen Modellierungswochen für Schüler:innen (<a href="https://www.cammp.online/21.php">CAMMP week</a>)</li> 
               <li><b>Seit 2015:</b> Organisation, Gestaltung und Betreuung zahlreicher mathematischer Modellierungstage für Schüler:innen (<a href="https://www.cammp.online/116.php">CAMMP day</a>, Aachen, Karlsruhe und Salzburg)</li>  
               <li><b>2017:</b> Vertretungslehrkraft am Einhard-Gymnasium Aachen</li>
               </ul>
               <div style="display: flex; justify-content: center; gap: 30px; margin-bottom: 20px;">
                <a href="https://www.cammp.online/" style="width: 45%; text-align: center;">
                    <img src="/images/cammp.png" alt="CAMMP logo" style="max-width: 100%; height: auto;">
                </a>
                <a href="https://ki-macht-schule.de/" style="width: 45%; text-align: center;">
                    <img src="/images/kims2.svg" alt="KImS Logo" style="max-width: 90%; height: auto;">
                </a>
                </div>
    design:
      columns: '2'
---
