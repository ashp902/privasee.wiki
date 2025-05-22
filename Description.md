<h3 data-pm-slice="1 3 []"><span>Development Overview</span></h3><p><span>This project was developed using the MERN stack and deployed to Google Cloud Run. It integrates Google Photos, Vision API, and Gemini API to detect and secure sensitive information in user-uploaded images.</span></p>
<h3><span>Major Code Files</span></h3>
<table>
<th>
<td>File</td>
<td>Purpose</td>
</th>
<tr>
<td></td>
<td>server/server.js</td>
<td>Express backend routes and logic</td>
</tr>
<tr>
<td></td>
<td>client/src/Dashboard.js</td>
<td>OCR + Vision + Blurring logic</td>
</tr>
<tr>
<td></td>
<td>client/src/Login.js</td>
<td>Google Sign-In using OAuth & GSI</td>
</tr>
<tr>
<td></td>
<td>client/src/context/AuthContext.js</td>
<td>Global auth state</td>
</tr>
<tr>
<td></td>
<td>models/SensitiveImage.js</td>
<td>Mongoose schema for logged images</td>
</tr>
</table>

