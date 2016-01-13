Nginx Helper plugin helps WordPress-Nginx work together nicely using FastCGI/proxy cache purging, Nginx map{}, rewrite support for permalinks & more.

Primarily this plugin will help you with 3 things:



	
  1. Removes index.php from permalinks when using WordPress with Nginx.

	
  2. Adds support for Nginx fastcgi_cache_purge & proxy_cache_purge directive from module. Provides settings so you can customize purging rules.

	
  3. Adds support for Nginx map{..} on a WordPress-multisite network installation. Using it Nginx can serve PHP file uploads even if PHP/MySQL crashes.




## Automatic Installation



	
    1. Go to `WordPress Dashboard > Plugins > Add New`

	
    2. In the search field type “Nginx Helper” and click Search Plugins.

	
    3. From the search results, pick Nginx Helper and click Install Now.

	
    4. WordPress will ask you to confirm to complete the installation.




	


## Manual Installation



	
    1. Download the `nginx-helper.zip` file.

	
    2. Go to `WordPress Dashboard > Plugins > Add New > Upload`

	
    3. Select the `nginx-helper.zip` file and upload it.

	
    4. Then  go to Plugins and activate it.





Tutorials To get Started, you will need to follow one or more tutorials below to get desired functionality:

	
  * [Nginx Map + WordPress-Multisite + Static Files Handling](https://easyengine.io/wordpress-nginx/tutorials/multisite/static-files-handling/)

	
  * [Nginx + WordPress + fastcgi_purge_cache](https://easyengine.io/wordpress-nginx/tutorials/single-site/fastcgi-cache-with-purging/)

	
  * [Nginx + WordPress-Multisite (Subdirectories) + fastcgi_purge_cache](https://easyengine.io/wordpress-nginx/tutorials/multisite/subdirectories/fastcgi-cache-with-purging/)

	
  * [Nginx + WordPress-Multisite (Subdomains/domain-mapping) + fastcgi_purge_cache](https://easyengine.io/wordpress-nginx/tutorials/multisite/subdomains/fastcgi-cache-with-purging/)

	
  * [Other WordPress-Nginx Tutorials](https://easyengine.io/wordpress-nginx/tutorials/)