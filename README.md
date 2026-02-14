I added a caching system to my project, which acts as a temporary storage for frequently accessed data to avoid accessing the database each time. 
The main component of the system is the CacheManager, which is implemented as a Singleton and uses a ConcurrentHashMap to store data while protecting it from simultaneous access by multiple users. 
We cache the most common requests: getAllWasteItems(), getRecyclableWasteItems(), and getWasteItemsByType(type). 
The first request causes a cache miss—we access the database, save the result in the cache, and serve it to the user. All subsequent requests receive a cache hit, and the data is served from the cache immediately. 
When data changes, the cache is automatically cleared to avoid displaying outdated information—for example, when creating a new waste item, cacheManager.evict("all_waste_items") is called. 
I also added a CacheController with the ability to manually clear the cache via DELETE /api/cache/clear, view the cache size via GET /api/cache/size, and delete a specific entry via DELETE /api/cache/evict/{key}. 
The system adheres to all SOLID principles. As a result, the application has become significantly faster and can serve more users without additional load on the database. 
The cache automatically syncs with the database when changes occur, always providing up-to-date data.
 




