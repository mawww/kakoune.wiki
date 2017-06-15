<table>
<thead><tr>
<th>Command</th>
<th>Output</th>
</tr><thead><tbody>

<tr><td>
echo foo
</td><td>
foo
</td></tr>

<tr><td>
echo 'foo'
</td><td>
foo
</td></tr>

<tr><td>
echo "foo"
</td><td>
foo
</td></tr>

<tr><td>
echo `foo`
</td><td>
`foo`
</td></tr>

<tr><td>
echo %{foo}
</td><td>
foo
</td></tr>

<tr><td>
echo %(foo)
</td><td>
foo
</td></tr>

<tr><td>
echo %sh{foo}
</td><td>
</td></tr>

<tr><td>
echo %sh{echo foo}
</td><td>
foo
</td></tr>

<tr><td>
reg a foo;echo %reg{a}
</td><td>
foo
</td></tr>

<tr><td>
reg a foo;echo %sh{$kak_reg_a}
</td><td>
</td></tr>

<tr><td>
reg a foo;echo %sh{echo $kak_reg_a}
</td><td>
foo
</td></tr>

</tbody></table>