What are the differences between a load balancer and an API gateway? 
 
First, let's clarify some concepts before discussing the differences. 
 
1️⃣ NLB (Network Load Balancer) is usually deployed before the API gateway, handling traffic routing based on IP. It does not parse the HTTP requests. 
 
2️⃣ ALB (Application Load Balancer) routes requests based on HTTP header or URL and thus can provide richer routing rules. We can choose the load balancer based on routing requirements. For simple services with a smaller scale, one load balancer is enough. 
 
3️⃣ The API gateway performs tasks more on the application level. So it has different responsibilities from the load balancer. 
 
The diagram below shows the detail. Often, they are used in combination to provide a scalable and secure architecture for modern web apps. 
 
Option a: ALB is used to distribute requests among different services. Due to the fact that the services implement their own rating limitation, authentication, etc., this approach is more flexible but requires more work at the service level. 
 
Option b: An API gateway takes care of authentication, rate limiting, caching, etc., so there is less work at the service level. However, this option is less flexible compared with the ALB approach. 

![image](https://github.com/user-attachments/assets/93617b5a-8556-4fd4-acc6-676b5e3cb64a)

Source/Credit: https://www.linkedin.com/posts/bytebytego_systemdesign-coding-interviewtips-activity-7286983507761856512-FZ-e?utm_source=share&utm_medium=member_desktop