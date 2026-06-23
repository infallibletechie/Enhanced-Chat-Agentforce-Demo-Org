<html>
    <script type='text/javascript'>
    	function initEmbeddedMessaging() {
    		try {
    			embeddedservice_bootstrap.settings.language = 'en_US'; // For example, enter 'en' or 'en-US'
    
    			embeddedservice_bootstrap.init(
    				'00DIf000000JSQy',
    				'Enhanced_Chat',
    				'https://trailsignup-52771297e4d6c7.my.site.com/ESWEnhancedChat1782224254670',
    				{
    					scrt2URL: 'https://trailsignup-52771297e4d6c7.my.salesforce-scrt.com'
    				}
    			);
    		} catch (err) {
    			console.error('Error loading Embedded Messaging: ', err);
    		}
    	};
    </script>
    <script type='text/javascript' src='https://trailsignup-52771297e4d6c7.my.site.com/ESWEnhancedChat1782224254670/assets/js/bootstrap.min.js' onload='initEmbeddedMessaging()'></script>
</html>
