Why is Redis so 𝐟𝐚𝐬𝐭?
The diagram below shows 3 main reasons: 
 
1️⃣ Redis is RAM-based. Access to RAM is at least 1000 times faster than access to random disks. Redis can be used as a cache to improve application responsiveness and reduce database load when used as a cache. 
 
2️⃣ Redis implements IO multiplexing and single-threaded execution. 
 
3️⃣ A number of efficient lower-level data structures are leveraged by Redis. By keeping these data structures in memory, serialization and deserialization costs are reduced. 
 
SortedSet, for example, makes the implementation of leaderboards so simple and efficient. On the other hand, a bitmap can be used to aggregate month-over-month login statuses. 

![image](https://github.com/user-attachments/assets/2279dfc3-e19f-4b13-9391-7f2368cb0509)

Source/Credit: https://www.linkedin.com/posts/bytebytego_systemdesign-coding-interviewtips-activity-7286639745001009152-urzu?utm_source=share&utm_medium=member_desktop