```php
RewriteCond %{REQUEST_URI} ^/upload/(.*)$
RewriteRule ^(.*)$ https://bhz.ru/$1 [L]
```