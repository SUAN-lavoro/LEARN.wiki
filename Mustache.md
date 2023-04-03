https://mustache.github.io/#demo


esempio di Roy:


```
<table class="tableT1">
<thead>
{{#title}}
<tr>
{{#th}}
<th>{{.}}</th>
{{/th}}
</tr>
{{/title}}
</thead>

<tbody>
{{#rows}}
<tr>
{{#th}}
<th>{{value}}</td>
{{/th}}

{{#td}}
<td class="{{class}}">{{value}}</td>
{{/td}}
</tr>
{{/rows}}
</tbody>

</table>

```