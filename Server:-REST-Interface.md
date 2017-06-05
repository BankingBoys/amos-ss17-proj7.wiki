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
<td>{ <br/>"email": "string (email format)", <br/> "password": "string",  <br/>"firstname": "string", <br/> "lastname": "string" <br/>}</td>
<td>(200) { "data": "string" }; <br/> (400) string</td>
</tr>

<tr>
<td>POST</td>
<td>"api/auth/login" </td>
<td>none </td>
<td>{ <br/>"email": "string (email format)",  <br/>"password": "password" <br/> }</td>
<td>(200) { "email":"string", "sessionid":"string" }; <br/> (400) string</td>
</tr>

<tr>
<td>POST </td>
<td>"api/auth/logout"</td>
<td> AUTHORIZATION = "token" </td>
<td>none </td>
<td>(200)  { "data": "string" } ;  <br/> (403) if not authenticated</td>
</tr>

<tr>
<td>GET </td>
<td>"api/banking"</td>
<td>AUTHORIZATION = "token"</td>
<td>none</td>
<td>(200) [ <br/>{  <br/>"id":"string",  <br/>"name":"string",  <br/>"bankaccounts": <br/>[  <br/>{"bankid":"string",  <br/>"name":"string",  <br/>"balance":0.0},  <br/>...  <br/>], <br/> "balance":517.59 <br/>},  <br/>... <br/>]; <br/>
(403) if not authenticated: String<br/>
(400) if bad request: String</td>
</tr>

<tr>
<td>POST</td>
<td>"api/banking"</td>
<td>AUTHORIZATION = "token"</td>
<td>
{<br/>
"bankcode": "string",<br/>
"banklogin": "string",<br/>
"pin": "string"<br/>
}
</td>
<td>
(201) if entity added: <br/>
{<br/>
"bankaccounts": [<br/>
{<br/>
"balance": 646.9699999999996,<br/>
"bankid": "string",<br/>
"name": "string"<br/>
},<br/>
...<br/>
],<br/>
"bankcode": "string",<br/>
"banklogin": "string",<br/>
"id": "string",<br/>
"name": "string"<br/>
}<br/>
(403) if not authenticated: String; <br/>
(400) if bad request -> most likely inputs false: String
</td>
</tr>

<tr>
<td>DELETE</td>
<td>"api/banking/{accessId}"</td>
<td>AUTHORIZATION = "token"</td>
<td>none</td>
<td>
(200) if entity removed; <br/>
(403) if not authenticated: String; <br/>
(400) if bad request -> most likely inputs false: String</td>
</tr>

<tr>
<td>DELETE</td>
<td>"api/banking/{accessId}/{accountId}"</td>
<td>AUTHORIZATION = "token"</td>
<td>none</td>
<td>
(200) if entity removed; <br/>
(403) if not authenticated: String; <br/>
(400) if bad request -> most likely inputs false: String
</td>
</tr>


<tr>
<td>PUT</td>
<td>"banking/sync"</td>
<td>AUTHORIZATION = "token"</td>
<td>
[<br/>
{<br/>
"bankaccessid": "string",<br/>
"bankaccountid": "string",<br/>
"pin": "string"<br/>
},</br>
...<br/>
]
</td>
<td>
(200) if success: <br/>


(403) if not authenticated: String; <br/>
(400) if bad request -> most likely inputs false: String
</td>
</tr>

</table>