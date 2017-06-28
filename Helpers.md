<h3>How to use helpers and create add forms or any other forms?</h3>
<p>if you want to draw an HTML forms, that's not big deal, you just need to instantiate class FORMS then you create a simple arry with what kind of fields you need, then you call the methode "Draw" to draw your form and that's all!</p>
<code>
$forme_or_page_name = new FORMS();

        $forme1 = array(
               array('DIVSTART','div_id','div_class')            
        );
$forme_or_page_name->Draw($form1);
</code>
in this example i just created a div start the result is : <code><div id="div_id" class="div_class"></code>



