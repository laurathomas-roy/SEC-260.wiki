**1. From the Introduction-Purpose of the RFC (Section 1.1), what was the intent of the first version of HTTP (0.9)?**

The intent of the first version of HTTP (0.9) was a much simpler protocol used for transferring raw data, as opposed to a more complex system, across the Internet.

**2. From that same section, what were some limitations of HTTP 1.0 that HTTP 1.1 addresses?**

Some of the limitations of HTTP 1.0 that were later addressed by HTTP 1.1 include hierarchical proxies, a need for persistent connectivity, and virtual hosts.

**3. Research one of the technologies you identified in Question 2 (limitation of HTTP 1.0).  Describe the technology in 3-4 sentences.**

I did research on virtual hosts. Virtual hosts are, most simply, hosting multiple websites on one machine. Virtual hosting started in the late 90s, where physical servers were capable of becoming multiple virtual servers through hypervisors/containers. Virtual hosting made it possible to use the physical capabilities of a machine (CPU, RAM, disk) to be shared with a virtual server, saving people money and time by needing less hardware to achieve the same outcome. Overall, virtual hosts make it possible to share and allocate resources on one machine to host several websites.

**4. Review Section 1.2 (Requirements) and briefly describe the terminology used to describe the significance of specific requirements**

The word MUST is used to explain items that most definitely have to be implemented. The word SHOULD is used to describe items that are recommended to be implemented, but there exist cases in where they may be ignored. Lastly, the word MAY is used to describe items that are optional in nature, and can be implemented if it "enhances" the overall usability and desired outcome.

**5. Review Section 4 (HTTP Message) and its sub-sections.  Describe a requirement that has to be implemented in order to comply with the protocol standard. Describe another requirement that is optional but strongly recommended.**

A requirement that MUST be implemented in order to comply with the protocol standard is Transfer-Encoding (4.3), which is used to make sure messages are safely and properly transferred. This is part of the transmission process and does not directly impact the message body itself. A requirement that SHOULD be implemented is servers returning the status code 400, or bad request, if a request that contains a message-body does not also contain a Content-Length. This is due to not being able to determine the length of the message without the Content-Length. Alternative, status code 411 (length required) can be responded with, if a valid Content-Length is required.