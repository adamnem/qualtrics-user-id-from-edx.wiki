Adrienne’s Notes on Qualtrics grabbing the edX UserID

FEATURE:
Embed a Qualtrics survey into edX and have it grab the anonymized userid from edX. Anonymized userid can then be matched up with the instructor’s download of anonymized IDs to userids spreadsheet to find out the identity of the user to match up to other analytics.

See this PDF from edX for a screenshot walkthrough:
https://drive.google.com/open?id=0B1pPHU5irC7Mc0NlclRjYkEtQ2s&authuser=0



## Basic steps:
1. Set up Qualtric survey
1.- go to Survey Flow options
1.- Add a new element, select Embedded Data and in field type uid and Save Flow
1. Launch Survey to get the URL and append to the end: &uid=%%USER_ID%%
1. In edX embed an iFrame with the survey

`<p>We'd like to know more about you!</p>`
`<p>Please complete the&nbsp;questionnaire&nbsp;below by <strong>12&nbsp;May 2015</strong>.</p>`
`<!--<p>If the questionnaire does not display correctly in this window, you can access the survey directly with <a href="https://dartmouth.co1.qualtrics.com/SE/?SID=SV_3HKmWgabhIsqiMZ&amp;uid=%%USER_ID%%" target="_blank">this link</a>.&nbsp;</p>-->`
`<p><iframe src="https://dartmouth.co1.qualtrics.com/SE/?SID=SV_3HKmWgabhIsqiMZ&amp;uid=%%USER_ID%%" height="1000px" width="850px"></iframe></p>`
`<p></p>`

***NOTE: it will change the appended ‘&uid=%%USER_ID%%’ to ‘&amp;uid=%%USER_ID%%’ Adrienne found initially this messed up grabbing the UID and changed it back to ‘&uid’ in the HTML code. But then going back in to Edit the code...changed it back to ‘&amp;uid’. It’s a bit of a Schrodinger’s problem...if you observe it, it will change.***

4. TEST to make sure it works. 
- Log in with a student account to the course and take the survey. 
- Go to Qualtrics and View Results. 
- Click on the Response ID for that survey your sample account just took. 
- At the very end look for ‘Embedded Data’ and a long ‘uid’, copy it.
- Go back to edX, Instructor Tools > Data Download and download “Get Student Anonymized IDs’ CSV
- search that CSV for the ‘uid’ from the sample survey and grab the actual USERID from first column
- you can uber-verify by then searching for that in edX (Gradebook, a problem view, etc.) and it should match up.
5. IF YOU EDIT THE COURSE SURVEY UNIT AND PUBLISH --- DO A TEST!  Again, I found that when it changed to &amp;  it BROKE the embedded data script. So be sure if you Edit that unit, go into the HTML and reset the ‘&’ and Save. Then test.

6. Periodically check Qualtrics View Results to be sure it’s still grabbing the ‘uid’ and has not broken.



