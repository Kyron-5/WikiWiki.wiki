# Welcome to the WikiWiki wiki!

<table class="tc-tag-manager-table">
   <tbody>
       <tr>
       <th><<lingo Colour/Heading>></th>
       <th class="tc-tag-manager-tag"><<lingo Tag/Heading>></th>
       <th><<lingo Count/Heading>></th>
       <th><<lingo Icon/Heading>></th>
       <th><<lingo Info/Heading>></th>
       </tr>
       <$list filter="[tags[]!is[system]sort[title]]">
       <tr>
           <td><$edit-text field="color" tag="input" type="color"/></td>
           <td><$macrocall $name="tag" tag=<<currentTiddler>>/></td>
           <td><$count filter="[all[current]tagging[]]"/></td>
           <td>
               <$macrocall $name="iconEditor" title={{!!title}}/>
           </td>
           <td>
               <$macrocall $name="toggleButton" state=<<qualifyTitle "$:/state/tag-manager/">> /> 
           </td>
       </tr>
       <tr>
           <td></td>
           <td colspan="4">
               <$reveal state=<<qualifyTitle "$:/state/tag-manager/">> type="match" text="open" default="">
                   <table>
                       <tbody>
                           <tr><td><<lingo Colour/Heading>></td><td><$edit-text field="color" tag="input" type="text" size="9"/></td></tr>
                           <tr><td><<lingo Icon/Heading>></td><td><$edit-text field="icon" tag="input" size="45"/></td></tr>
                       </tbody>
                   </table>
               </$reveal>
            </td>
        </tr>
        </$list>
<tr>
<td></td>
<td>
{{$:/core/ui/UntaggedTemplate}}
</td>
<td>
<small class="tc-menu-list-count"><$count filter="[untagged[]!is[system]] -[tags[]]"/></small>
</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
