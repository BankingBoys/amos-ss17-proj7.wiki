# Server: REST Interface

<table>
<tr>
<th>Method Type</th>
<th>URI</th>
<th>Input Header</th>
<th>Input Body</th>
<th>(Status) Response Body</th>
</tr>

<tr>
<td>POST</td>
<td>"/api/auth/register"</td>
<td>none</td>
<td>{ </br>"email": "string (email format)", </br> "password": "string",  </br>"firstname": "string", </br> "lastname": "string" </br>}</td>
<td>(200) { "data": "string" }; </br> (400) string</td>
</tr>

<tr>
<td>POST</td>
<td>"api/auth/login" </td>
<td>none </td>
<td>{ "email": "string (email format)",	"password": "password" }</td>
<td>(200) {"email":"string","sessionid":"string"}; (400) string</td>
</tr>

<tr>
<td>POST </td>
<td>"api/auth/logout"</td>
<td> AUTHORIZATION = "token" </td>
<td>none </td>
<td>(200)  { "data": "string" } ; (403) if not authenticated</td>
</tr>

<tr>
<td>GET </td>
<td>"api/banking"</td>
<td>AUTHORIZATION = "token"</td>
<td>none</td>
<td>[{ "id":"string", "name":"string", "bankaccounts":[ {"bankid":"string", "name":"string", "balance":0.0}, ... ], "balance":517.59}, ...]</td>
</tr>

<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>

</table>