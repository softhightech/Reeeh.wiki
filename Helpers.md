<h3>How to use helpers and create add forms or any other forms?</h3>
<p>If you want to draw an HTML forms, that's not big deal, you just need to instantiate class FORMS then you create a simple arry with what kind of fields you need, then you call the methode "Draw" to draw your form and that's all!</p>
<code>
$my_helper = new FORMS();

        $form1 = array(
               array('DIVSTART','div_id','div_class')
        );
$my_helper->Draw($form1);
</code>
In this example i just created a div start the result is : `<div id="div_id" class="div_class">`

<h2>More helpers : </h2>

<h3>Add a div start</h3>

<code>
array('DIVSTART','div_id','div_class')
</code>
Result : 
<code>
<div id="div_id" class="div_class">
</code>


<h3>Input type Text</h3>

<code>
array('TEXT','name','size','class', 'id', 'tab index','disabled or not if not let it empty','style', 'value' )
</code>

<h3>Input type Password</h3>
<code>
array('PASSWORD','name','size','class', 'id', 'tab index')
</code>

<h3>Input type Hidden</h3>
<code>
array('HIDDEN','name','size','class', 'id', 'value')
</code>

<h3>Title</h3>
<code>
array('TITLE','class','id','style', 'content')
</code>

<h3>Label</h3>
<code>
array('LABEL','name','class','id', 'FORCED if required')
</code>

<h3>Span</h3>
<code>
array('SPAN','name','class','id', 'FORCED if required')
</code>

<h3>File</h3>
<code>
array('FILE','name','class','id')
</code>

<h3>Textarea</h3>
<code>
array('TEXTAREA','name','cols','class','id','tab index','true if disabled')
</code>

<h3>Button to add simple button</h3>
<code>
array('BUTTON','value','name','class','id','tab index')
</code>

<h3>Button to add action button</h3>
<code>
array('CBUTTON','value','name','class','id','javascript code and the action will be on click')
</code>

<h3>Checkbox</h3>
<code>
array('CHECKBOX','name','class','id','value','checked if checked')
</code>

<h3>Radio box</h3>
<code>
array('RADIO','name','class','id','value','checked if checked','label value','label id','label class')
</code>

<h3>Select box</h3>
<code>
array('COMBO','name','class','id','table name','id','field name')
</code>



