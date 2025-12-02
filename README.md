\# Resume Analyzer



Resume Analyzer is an interactive ATS (Applicant Tracking System) dashboard built in Python using Dash.

It allows recruiters and HR teams to score, rank, and filter resumes based on skills, experience, and education.



\## Features:



\- Upload multiple resumes in PDF or DOCX formats.

\- Automatically extract text from resumes.

\- Calculate ATS scores using:

  - Skills match (Python, SQL, Machine Learning, Data Analysis, Excel)

  - Years of experience

  - Education level (Bachelor, Master, PhD)

\- Convert ATS scores to grades (A, B, C, D).

\- Interactive dashboard to filter candidates by:

  - Minimum years of experience

  - Minimum ATS score

\- View a sortable candidates table with resume filename, score, grade, and experience.





\## Installation:



1\. Install dependencies:



   pip install -r requirements.txt



2\. Download NLTK stopwords:



   import nltk

   nltk.download('stopwords')





\## Usage:



1\. Run the dashboard:

   from jupyter\_dash import JupyterDash

   app.run\_server(mode='inline', debug=True)

2\. Upload resumes when prompted.

3\. Use sliders to filter candidates by experience and ATS score.

4\. View the candidates table with ATS score, grade, and experience.





\## ATS Scoring Logic:



\- Skills Match: max 50 points

\- Experience: max 30 points (capped at 10 years)

\- Education: max 20 points (Bachelor, Master, PhD)

\- Total Score = Skills + Experience + Education



ATS Score -	Grade:



80–100 :	A

60–79  :	B

40–59  : 	C

<40    : 	D



\## Supported Resume Formats:



\- PDF (.pdf)

\- Word Document (.docx)



\## Dependencies:



\- Python 3.9+

\- dash==2.13.0

\- dash-bootstrap-components

\- jupyter-dash==0.4.2

\- plotly

\- pandas

\- nltk

\- pdfplumber

\- python-docx

