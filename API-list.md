API Reference V1

== Heartbeat ==
This is used to check if the service is up.

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/heartbeat</td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td>empty</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
            </td>
        </tr>
        <tr>
            <th>Response ERROR</th>
            <td>no response</td>
        </tr>
    </tbody>
</table>

++++

== creating an election ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>POST</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/save </td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td> <pre> {
"name" : "election1",
"startTime" : "2019-05-05T06:14:07.017+0000",
"endTime" : "2019-05-06T06:14:07.017+0000" 
 } </pre> </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== editing an election ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>PUT</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/update </td>
        </tr>
        <tr>
            <th>Request Body</th>
            <td> <pre> {
"id":"1",
"name" : "election1",
"startTime" : "2019-05-05T06:14:07.017+0000",
"endTime" : "2019-05-06T06:14:07.017+0000" 
 } </pre> </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== removing an election ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/{electionId}/remove </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
                <strong>200</strong> OK
<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== get election details ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/{electionId}/get</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>
Sample Answer :
<pre>

{
  "data": {
    "id": 1,
    "name": "election2",
    "startTime": "2019-05-05T06:14:07.000+0000",
    "endTime": "2019-05-05T06:14:07.000+0000"
  },
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== get all elections ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td> GET </td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/all</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>

Sample Answer:
<pre>
{
  "data": [
    {
      "id": 1,
      "name": "election2",
      "startTime": "2019-05-05T06:14:07.000+0000",
      "endTime": "2019-05-05T06:14:07.000+0000"
    }
  ],
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++
== check if election exists ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/exists</td>
        </tr>
		<tr>
            <th>Parameter Query</th>
            <td>  electionId : Integer </td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>

<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== creating a choice for an election ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>POST</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>election/{electionId}/choices/save</td>
        </tr>
     <tr>
            <th>Request Body</th>
            <td> 
<pre>
{
	"choice" : "option1"
}
</pre>
</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>

<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== editing a choice of an election ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>PUT</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/{electionId}/choices/{choiceId}/edit</td>
        </tr>
<tr>
            <th>Request Body</th>
            <td> 
<pre>
{
	"choice" : "option1"
}
</pre>
</td>
        <tr>
            <th>Response OK</th>
            <td>

<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== removing a choice from an election  ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/{electionId}/choices/{choiceId}/remove</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>

<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++
== get election choices ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/{electionId}/choices/all</td>
        </tr>

        <tr>
            <th>Response OK</th>
            <td>
Sample Answer
<pre>
{
  "data": [
    {
      "id": 2,
      "choice": "option1"
    }
  ],
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++

== increment total vote number for an election ==

++++

<table>
    <tbody>
        <tr>
            <th>HTTP Method</th>
            <td>GET</td>
        </tr>
        <tr>
            <th>URL</th>
            <td>/elections/votes/increment</td>
        </tr>
        <tr>
            <th>Response OK</th>
            <td>

<pre>
{
  "message": "successful"
}
</pre>
            </td>
        </tr>
    </tbody>
</table>

++++
{empty} +