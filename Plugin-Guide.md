# Plugin Guidelines to work correctly with PHP-PM.

Don't
* use exit or die in Plugin
* use echo something in Controller, append it to Response body
* place states in class properties.


# How can i reset my code before a request or after?

The Shopware PPM Bootstrap fires two events `PPM_Request_preHandle` and `PPM_Request_postHandle` with `app` (Shopware Kernel) as parameter to reset or start services on request cycle.

# How can i force a worker or all workers to restart?

Add `X-PPM-Restart` Header with `worker` or `all` in the Response.