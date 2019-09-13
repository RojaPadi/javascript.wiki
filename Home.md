<div class="markdown-body">
          <h2>
<a id="user-content-post-apicoinbenecomv1tradebalance" class="anchor" href="#post-apicoinbenecomv1tradebalance" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>GET /api/orders?type=Admin&filter={"page":1,"limit":20,"sortfield":"created","direction":"desc","criteria":[{"key":"status","value":"Pending","type":"eq"}]}</h2>
<p><strong>Permission</strong></p>
<p>Trade APIs are private. When using trade APIs, you need to sign with API ID and Secret has trade permission.</p>
<p><strong>Parameters</strong></p>
<table>
<thead>
<tr>
<th align="left">parameter</th>
<th align="left">type</th>
<th align="left">mandatory</th>
<th align="left">value(s)</th>
<th align="left">remarks</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">status</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left">exchange</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">token</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">sign</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
</tbody>
</table>
<p><strong>Response</strong></p>
<table>
<thead>
<tr>
<th align="left">name</th>
<th align="left">type</th>
<th align="left">mandatory</th>
<th align="left">value(s)</th>
<th align="left">remarks</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">status</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left">ok, error</td>
<td align="left"></td>
</tr>
<tr>
<td align="left">orderId</td>
<td align="left">string</td>
<td align="left"></td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">email</td>
<td align="left">string</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
<tr>
<td align="left">amount</td>
<td align="left">number</td>
<td align="left">true</td>
<td align="left"></td>
<td align="left"></td>
</tr>
</tbody>
</table>
<p><strong>Please be noted that parameter names are case sensitive.</strong></p>
<h3>
<a id="user-content-response-sample" class="anchor" href="#response-sample" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Response Sample</h3>
<p><strong>GET v1/orders</strong></p>
<pre><code>{
    {"respCode":200,"respMessage":"Orders records found successfully","orders":[{"_id":"5bf39f7b8dcf3730f0ac6b09","orderId":"1000015019","status":"Pending","emailid":"ckahuja@gmx.us","userName":"chetan Ahuja","userId":"5bf352748dcf3730f0aa428b","orderType":"Market","pair":"BUX/ETH","type":"BUY","fromCurrency":"ETH","toCurrency":"BUX","__v":0,"createdBy":{"user":"5bf352748dcf3730f0aa428b"},"active":true,"isPackageBot":false,"isBot":false,"created":"2018-11-20T05:45:31.077Z","fee":0.2,"adminCharge":0,"matchedOrders":[],"orders":[],"matchTotalTradeAmountWithFee":0,"matchTotalTradeAmount":0,"matchTradeAmount":0,"newTotalAmountWithFee":0,"newTotalAmount":0,"newPrice":0,"newAmount":0,"tradeLeftAmount":200,"amount":200,"price":0,"totalAmount":0,"totalAmountWithFee":0}]
</code></pre>
<h3>
<a id="user-content-error-code" class="anchor" href="#error-code" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Error Code</h3>
<ul>
<li>Did not use POST method</li>
</ul>
<pre><code>{
    "description":"Invalid Request Method.",
    "status":"error",
    "timestamp":1516801104095
}
</code></pre>
<ul>
<li>Incorrect parameter or parameter missing (Please be noted parameter names are case sensitive, the params should be encode with UTF-8 char set)</li>
</ul>
<pre><code>{
    "description":"Invalid Param.",
    "status":"error",
    "timestamp":1516801104095
}
</code></pre>
<ul>
<li>Incorrect sign</li>
</ul>
<pre><code>{
    "description":"Invalid Sign.",
    "status":"error",
    "timestamp":1516801104095
}
</code></pre>
<ul>
<li>Server busy</li>
</ul>
<pre><code>{
    "description":"System Busy.",
    "status":"error",
    "timestamp":1516801104095
}
</code></pre>

        </div>