# Chartiers Valley BoardDocs Link Extractor

The Chartiers Valley School District moved their online school board meetings to [BoardDocs](https://go.boarddocs.com/pa/cvsdpa/Board.nsf/Public).
This platform is intentionally worse than the previous one, using encrypted javascript calls in leiu of HTML links making archival
challenging. The switch to this platform was a step backwards in transparency and a step further into making public 
records more challenging to access to preserve. 

This script extracts the HTML links from the agenda PDF of each BoardDocs
meeting. The output in a `.txt` file with one link per new line to be used as
input for [grab-site](https://github.com/ArchiveTeam/grab-site).

Go to the BoardDocs page for the meeting in question. Click `Download Agenda as PDF`. Use that PDF as
input to this script as the only CLI arg. A `urls.txt` file will be generated on the class path.

See the [Chartiers Valley Historical Society Board Archives](https://chartiersvalley.com/archive-board) for more.