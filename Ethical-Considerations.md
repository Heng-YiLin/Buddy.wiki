# Ethics, Security, and Data Privacy
Throughout the development of the Buddy platform, we relied on a comprehensive ethical framework drawn from the work of Lian Loke and Ben Matthews (Loke & Matthews, 2020). Their framework outlines six key aspects of ethical decision-making that guided our design and implementation processes:

1. **Awareness** – The capacity to recognise and differentiate between conflicting sets of values (personal, professional, users/stakeholders, business, society/culture).
2. **Articulation** – The ability to reason and discuss the relative merits of different viewpoints and how specific value systems can lead to different design decisions.
3. **Anticipation** – The ability to forecast both intended and unintended consequences of the platform’s use and misuse, as well as user agendas.
4. **Advocacy** – The confidence to take an ethical stance, supported by critical engagement with multiple value systems and design outcomes.
5. **Action** – The ability to follow through on ethical choices and uphold the selected value systems during the design process.
6. **Accountability** – The maturity to recognise personal and team strengths and weaknesses in ethical design and maintain integrity throughout the project.

This framework proved invaluable in ensuring that our project not only met its functional goals but also aligned with societal, cultural, and professional ethical standards. By following this structure, we were able to systematically address the ethical implications of our design choices, prioritising the well-being of the community we aimed to serve.

## 1. **Awareness**

In developing the Buddy platform, we navigated the diverse and sometimes conflicting value systems of immigrant parents, schools, and our own professional ethics. Understanding these diverse perspectives was critical to ensuring that the platform served the needs of users in a culturally sensitive, secure, and inclusive way.

**How We Met This Requirement**: Through comprehensive user research, including interviews and surveys, we gained insight into the cultural backgrounds, needs, and values of immigrant parents and other stakeholders. This helped us recognise ethical challenges such as cultural insensitivity, bias in representation, and privacy concerns. We included multilingual support in our design that would go beyond basic translation, incorporating cultural nuances to ensure that the platform felt welcoming and respectful. Additionally, we designed the platform to give users control over how much personal information they shared, making all fields except for essential authentication details optional. This empowered users to engage with the platform at their own comfort level and can be seen in Figure 1.

![image](https://github.com/user-attachments/assets/c73fa433-c60e-4a7d-ab13-146cd2524c51)

*Figure 1: Sign-Up Screen on Mobile Display*

To prevent cultural marginalisation, we ensured that no one cultural group dominated the visual or interaction design. By avoiding culturally specific symbols, colours, or language, and offering a neutral, user-centric interface, we fostered inclusivity. This design allows users to customise interactions based on their own cultural preferences, such as opting out of sharing information that they may perceive as sensitive.

**Why This is Core**: Ensuring cultural inclusivity and security was essential to build trust and engagement. Many immigrant parents already felt marginalised, so it was critical that the platform made them feel safe and respected. By making the system intuitive and adaptable to different user needs, we provided an environment where users could connect without feeling excluded.

**Consequences of Disregard**: Had we not taken these diverse value systems into account, the platform could have alienated non-English speakers and compromised trust, especially if users feared their personal information was not secure. This would have undermined the platform’s goal of reducing isolation and fostering connections.

## 2. **Articulation**

Throughout the development process, we had to articulate and balance different viewpoints and value systems. This meant reasoning through the diverse needs of our users and stakeholders and deciding how best to design a platform that would meet their varied needs without compromising on ethical principles.

**How We Met This Requirement**: One significant ethical dilemma we faced was whether to prioritise digital interactions or promote in-person connections. Some parents preferred digital interactions for convenience and anonymity, while others sought real-world connections to overcome social isolation. We articulated these competing values and designed a hybrid model that facilitated digital communication for ease of access but also encouraged in-person meetups through events and community building features. This balanced the convenience of online tools with the emotional need for face-to-face interactions. We supported this by integrating both a mobile system that is accessed via users' phones, and a physical screen that can be seen when attending schools for pick-up/drop-off of children.

**Why This is Core**: Articulating these competing values ensured that the Buddy platform could serve multiple stakeholders without compromising its ethical foundation. By reasoning through these ethical dilemmas, we created a system that balanced operational efficiency with user-centred design.

**Consequences of Disregard**: Without these discussions, the platform might have prioritised convenience over meaningful connections, potentially resulting in an impersonal user experience. If online interactions were the sole focus, parents looking for deeper, in-person connections might have felt that their needs were ignored.

## 3. **Anticipation**

We proactively anticipated potential misuses and unintended consequences of the Buddy platform. This involved considering not only how the platform would be used as intended but also how it might be misused or exploited by bad actors.

**How We Met This Requirement**: One of the most significant risks we anticipated was the possibility of data breaches. As the platform involved sensitive information such as parent identities, school details, and event locations, we recognised that unethical behaviour could lead to severe consequences, such as hate crimes or fraud. If our system were to be deployed, we planned to implement encryptions for all personal data and communications, minimising the risk of exposure even in the event of a security breach. Additionally, we limited the collection of personally identifiable information (PII) to only what was necessary for facilitating connections and managing events.

Another challenge was preventing bias in the buddy-matching feature. If left unchecked, the system might have promoted homogeneity by matching users based on similar backgrounds. We refined the system to prioritise diversity while also giving users the option to filter connections based on preferences such as language, location, or shared interests. This ensured that the system promoted both cross-cultural and mono-cultural connections, depending on the user’s preferences, and can be seen in Figure 2.

![image](https://github.com/user-attachments/assets/e866bd67-58cd-4cbc-ac0d-0907ed3c0b14)

*Figure 2: Buddies Screen in Mobiler Display*

Finally, we foresaw potential accessibility issues. We recognised that not all immigrant parents would be equally familiar with technology, so we made sure the platform was accessible to all users by designing an intuitive, user-friendly interface. We followed key design principles such as consistency, ensuring that buttons, icons, and navigation patterns were uniform across the platform; simplicity, minimising the number of steps required to complete tasks; and visibility, making important features and actions clearly visible to users at all times. We also applied the principle of feedback, providing immediate responses to user actions (e.g., notifications for upcoming events through the calendar) to reduce confusion. To further enhance accessibility, we would look to be integrating tutorials and customer support (in the form of FAQs) in multiple languages, helping users with different language backgrounds to easily navigate and interact with the platform.

**Why This is Core**: Anticipating these risks was essential for creating a safe and inclusive platform. Addressing concerns about data security and bias ensures that users could trust the platform to respect their privacy and foster meaningful, cross-cultural connections.

**Consequences of Disregard**: Without these proactive measures, the platform could have been vulnerable to security breaches, harming user trust. Similarly, if bias had not been addressed, the platform might have reinforced social divisions rather than bridging them. 

## 4. **Advocacy**

We actively advocated for ethical principles throughout the project, ensuring that user privacy, security, and cultural inclusivity were not just considered but prioritised in every aspect of the design process.

**How We Met This Requirement**: From the outset, we advocated for strong data security and user privacy. We ensured that the platform adhered to the Privacy Act 1988 (Office of Parliamentary Counsel, Canberra, 2024), providing users with control over what information they chose to share. For example, the sign-up process only required authentication details, while other personal data, such as location or interests, was optional and customisable by the user. On top of this, our system would implement encryption for sensitive data if this were to be deployed.

We also championed cultural inclusivity by ensuring that the platform supported multiple languages and avoided culturally biased design elements. Our UI design was intentionally neutral, and we worked closely with our primary stakeholders through our user research and evaluations to ensure that our implementation of these translation services was not just accurate, but also culturally appropriate. We consistently advocated for a design that felt welcoming and accessible to parents from all backgrounds.

**Why This is Core**: Advocacy for ethical principles ensured that the platform aligned with the needs of our users. By considering inclusivity and data security, we built a platform that users could trust, which was crucial for encouraging participation and building connections.

**Consequences of Disregard**: Failing to advocate for these principles could have resulted in a system that prioritised operational efficiency over user safety and trust. This would have led to disengagement from parents, especially those who were already apprehensive about using digital tools.

## 5. **Action**

We took concrete actions to ensure that the ethical principles we advocated for were embedded in the design of the Buddy platform. These actions translated our discussions into practical features that directly benefited our users.

**How We Met This Requirement**: To secure user data, we planned to implement multi-factor authentication and encryption for all sensitive information, such as event locations and personal profiles. This protected users’ data from unauthorised access while giving them control over the information they chose to share.

On the inclusivity front, we ensured that the platform was culturally appropriate and easy to use for people with a lower level of digital literacy. This was done through our multiple iterations of surveys, interviews, and evaluations as we worked closely with stakeholders to provide features that are easy to understand, linking up with the users existing mental model of how everything should operate. The buddy-matching filter allowed users to connect with others based on language, interests, or background, while also promoting cross-cultural exchanges for users who wanted to expand their social networks, as seen in Figure 2.

**Why This is Core**: Taking concrete action on our ethical commitments was critical to the platform’s success. By implementing these measures, we ensured that the Buddy platform was secure, inclusive, and accessible to all users, regardless of their cultural background or technological proficiency.

**Consequences of Disregard**: Failing to act on our ethical commitments could have left the platform vulnerable to data breaches or cultural insensitivities, which would have severely damaged user trust and engagement. This would have compromised the platform’s goal of fostering meaningful connections among immigrant parents.

### 6. **Accountability**

Finally, we held ourselves accountable for the ethical decisions we made throughout the project. This involved not only taking responsibility for the platform’s successes but also acknowledging areas where we could improve and setting clear limits on what the platform could achieve.

**How We Met This Requirement**: We were transparent with users about what Buddy could and could not do. For example, while we took responsibility for the initial connections made on the platform, we were clear that we could not monitor or guarantee the quality of in-person interactions, nor was the system design to deepen relationships beyond the initial interactions. This was done with the idea that people already understand how to maintain relationships, as informed by our initial desk research. Similarly, we maintained accountability for data security and how we would secure information but made it clear that parents were responsible for their personal conduct on the platform.

To maintain accountability, we created feedback mechanisms that allowed users to report any issues, whether technical, ethical, or cultural. This is best represented in our forum page found in Figure 2. As a future implication, it would be integral to explore how we would handle such reports, and what this would look like for ensuring ethical security in our system. Questions around cultural sensitivity in posting, as well as the inclusion of terms and conditions for users to adhere to as part of joining our system would be necessary in making the report function useful.

**Why This is Core**: Accountability ensures that we remain committed to ethical excellence throughout the project. By clearly defining our responsibilities, we build trust with our users and create a platform that is reliable and transparent.

**Consequences of Disregard**: Without accountability, users might have felt unsupported or misled about what the platform could offer. This could have led to dissatisfaction, disengagement, and disagreement if security or ethical breaches occurred without proper oversight.

## Personal and Professional Ethics

In addition to the ethical framework discussed, we grounded our design process in the ACS Code of Professional Ethics (ACS, 2023). This code emphasises the values of honesty, trustworthiness, and respect for others—principles we adhered to throughout the project.

We aligned our decision-making with the core ACS values. For example, we ensured transparency by clearly communicating how user data would be handled, as specified in the ACS’s guidance on honesty and trustworthiness. Users had control over their personal information, deciding what they were comfortable sharing. We also upheld the principle of respect by creating an inclusive platform that accounted for different cultural needs and experiences, ensuring no group was marginalised.

## Reflection and Future Questions for Investigation

As we concluded our project, we also took the time to reflect on how we approached the landscape of ethics, security, and data privacy. Table 1 explores various questions and implications that need to be explored before this project could be taken to a higher scope. 

| **Question/Implication** | **Purpose** |
| --- | --- |
| *How can we effectively control and facilitate in-person events to prevent situations such as hate crimes?* | This question raises the challenge of ensuring user safety at in-person events. It emphasises the platform’s responsibility beyond data security, focusing on physical safety. |
| *What measures can be put in place to verify the authenticity and intentions of users attending events?* | It’s crucial to go beyond identity verification to ensure that attendees have good intentions, addressing risks like harmful or malicious users at in-person events. |
| *How can we establish clear, actionable protocols for moderating and responding to reports of unethical behaviour during events?* | Protocols for handling unethical behaviour are necessary to protect users in real-world settings. This question pushes for a structured approach to safety during events. |
| *What role should the platform play in providing resources or support for conflict resolution or mediation in the event of cultural misunderstandings or disputes?* | The platform’s role should extend to offering tools for handling conflicts that arise from diverse cultural backgrounds, ensuring a harmonious user experience. |
| *How can we account for varying legal and cultural norms in different regions when hosting events that involve users from diverse backgrounds?* | Addressing different legal and cultural norms ensures the platform's ethical standards are adaptable and culturally sensitive, making it safer for diverse users. |
| *What long-term monitoring systems can we implement to assess the ongoing effectiveness of our ethical safeguards, particularly as the user base and event participation grow?* | Continuous monitoring and adaptability of ethical safeguards are essential to ensure long-term user protection as the platform evolves. |
| *How can we encourage users to take ownership of their safety while using the platform and during in-person events?* | Empowering users to prioritise their own safety fosters a sense of responsibility without eroding their trust in the platform. |

While we took deliberate actions to meet ethical requirements, future iterations of the platform could benefit from further enhancements. For example, community-specific onboarding tutorials and more robust in-person event management could enhance cultural sensitivity and user safety. Incorporating comprehensive terms and conditions would also improve the platform’s ethical security.

## References

- Loke, L., & Matthews, B. (2020). Scaffolding of Interaction Design Education Towards Ethical Design Thinking. *Design Science and Innovation*, 165–181. https://doi.org/10.1007/978-981-15-5780-4_8
- ACS. (2023). *Ethic and Discipline*. Www.acs.org.au. https://www.acs.org.au/memberships/professional-ethics-conduct-and-complaints.html
- Office of Parliamentary Counsel, Canberra. (2024). Privacy Act 1988. https://www.legislation.gov.au/C2004A03712/latest/text

## Appendix

<img width="657" alt="image" src="https://github.com/user-attachments/assets/a9f5cdb2-3486-4f4a-a478-76a7c45c9afc">




