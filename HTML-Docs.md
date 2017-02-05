
#HTML

###Toggle
Toggle a specified element when clicked.

    <div data-toggle="#toggle-me">I'm a button </div>
    <div id="toggle-me">I will be toggled on and off.</div>


###Quick Forms
Make any element link to something.

    <div data-href="/go-here">Click Me </div>
 
 Make any element create a http request.  
 

    <div data-href="/go-here" 
		 data-request="POST" 
		 Click Me 
	</div>
Add some custom inputs with JSON too! 


    <div data-href="/go-here" 
		 data-request="POST" 
		 data-json='{ 
		     "key":"value", 
			 "key2":"value2" 
		 }'> 
		 Click Me 
	</div>
Finally make it AJAX compatible! 

    <div data-ajax="TRUE"
         data-href="/go-here" 
		 data-request="POST" 
		 data-json='{ 
		     "key":"value", 
			 "key2":"value2" 
		 }'> 
		 Click Me 
	</div>