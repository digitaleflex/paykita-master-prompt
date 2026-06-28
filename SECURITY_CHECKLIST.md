# SECURITY_CHECKLIST

This checklist is organized by domain and is intended to support comprehensive security reviews across applications, infrastructure, privacy, and compliance.

## 1. Governance and Organization
1. Define security ownership for each application and service.
2. Maintain a current information security policy.
3. Establish a security steering committee or review board.
4. Document secure development lifecycle requirements.
5. Ensure security training is provided to developers.
6. Track security risks in a centralized registry.
7. Define incident response roles and contact lists.
8. Validate vendor security requirements for third-party services.
9. Review contracts for security and privacy clauses.
10. Conduct annual security awareness training.
11. Maintain an asset inventory for deployed systems.
12. Review and approve architectural changes from a security perspective.
13. Define acceptable use and classification for data.
14. Ensure executive sponsorship for security initiatives.
15. Align security controls to regulatory requirements.
16. Conduct periodic security maturity assessments.
17. Maintain a threat model for critical systems.
18. Set risk acceptance criteria and owner approvals.
19. Schedule regular penetration tests and vulnerability assessments.
20. Document secure coding standards and guidelines.

## 2. Architecture and Design
21. Validate threat model assumptions for new features.
22. Design for defense-in-depth across trust boundaries.
23. Use secure authentication and authorization patterns.
24. Minimize data exposure through access control.
25. Encrypt sensitive data at rest and in transit.
26. Separate sensitive workloads into isolated environments.
27. Use secure defaults for configuration parameters.
28. Avoid embedding secrets directly in source code.
29. Review architecture diagrams for outdated services.
30. Validate network segmentation for sensitive systems.
31. Enforce least privilege for service-to-service access.
32. Harden API boundaries and gateway controls.
33. Ensure secure error handling without leaking secrets.
34. Validate administrative interfaces are isolated.
35. Use standardized libraries for authentication and crypto.
36. Review third-party integration design for trust boundaries.
37. Ensure session tokens are short-lived and revocable.
38. Plan for secure deployment and rollback procedures.
39. Evaluate cloud provider security features before use.
40. Review secure design patterns for common threats.

## 3. Authentication
41. Enforce strong password complexity and length requirements.
42. Implement MFA for all privileged accounts.
43. Protect authentication endpoints from brute force attacks.
44. Use secure password storage with bcrypt or Argon2.
45. Avoid sending plaintext passwords over email or logs.
46. Validate identity proofing processes for account creation.
47. Use tokens with explicit expiration and renewal controls.
48. Protect session cookies with Secure and HttpOnly flags.
49. Validate session invalidation on logout.
50. Use federated identity only when trust is established.
51. Protect API keys and secrets with rotation policies.
52. Monitor failed login attempts and alert on anomalies.
53. Implement adaptive authentication for risky transactions.
54. Enforce account lockout thresholds intelligently.
55. Use device attestation or browser fingerprinting as needed.
56. Review password recovery flows for abuse.
57. Use CAPTCHAs only when necessary and accessible.
58. Enforce unique usernames or identifiers.
59. Protect multi-factor enrollment and recovery channels.
60. Periodically review privileged account access.

## 4. Authorization
61. Implement role-based access control (RBAC) for users.
62. Enforce object-level authorization checks.
63. Avoid client-side authorization enforcement.
64. Use ACLs or policy engines for fine-grained access.
65. Validate authorization on every sensitive request.
66. Segregate duties for administrators and operators.
67. Review authorization rules after major changes.
68. Protect admin-level APIs and management consoles.
69. Use claim validation for JWT-based authorization.
70. Log authorization failures for auditing.
71. Avoid default allow or permissive policies.
72. Verify access control lists are updated when roles change.
73. Audit service account permissions regularly.
74. Use least privilege for all database accounts.
75. Reject requests with missing or malformed authorization data.
76. Validate multi-tenant isolation boundaries.
77. Avoid role explosion with too many overlapping permissions.
78. Test authorization using negative test cases.
79. Restrict data export and bulk access endpoints.
80. Ensure separation between read and write privileges.

## 5. Session Management
81. Use secure cookie attributes for session cookies.
82. Rotate session identifiers on authentication.
83. Invalidate sessions after password changes.
84. Enforce session timeout for inactivity.
85. Protect against session fixation attacks.
86. Use same-site restrictions for cookies.
87. Protect session storage from unauthorized access.
88. Avoid exposing session IDs in URLs.
89. Sign session tokens to prevent tampering.
90. Monitor session anomalies and unusual locations.
91. Allow users to revoke active sessions.
92. Use short-lived refresh tokens when appropriate.
93. Log session creation and termination events.
94. Enforce re-authentication for high-risk actions.
95. Prevent session replay using nonce or fingerprinting.
96. Review persistent login features for security.
97. Use browser storage responsibly for tokens.
98. Avoid storing sensitive data in session state.
99. Validate session integrity on each request.
100. Implement device trust policies for long-lived sessions.

## 6. Input Validation
101. Validate all inbound data against expected schema.
102. Reject unexpected HTTP methods.
103. Normalize input before validation.
104. Guard against SQL injection with parameterized queries.
105. Use allow-lists for permitted values.
106. Avoid blacklisting dangerous characters.
107. Validate file uploads by type and size.
108. Use strict JSON schema validation for APIs.
109. Sanitize HTML input before rendering.
110. Validate headers, query strings, and path parameters.
111. Protect against command injection and shell escapes.
112. Reject malicious XML and JSON payloads.
113. Use dedicated libraries for parsing untrusted input.
114. Validate numeric ranges and date formats.
115. Confirm file names and paths are canonicalized.
116. Enforce correct MIME type handling.
117. Validate data before passing it to backend services.
118. Reject unsupported content types.
119. Guard against HTTP header injection.
120. Use input validation at every trust boundary.

## 7. Output Encoding and Formatting
121. Encode output for the target context.
122. Use templating frameworks that auto-escape data.
123. Validate untrusted data before rendering it.
124. Use content security policy headers.
125. Avoid reflecting raw input in error messages.
126. Sanitize markdown or rich text before display.
127. Protect against open redirect by validating destinations.
128. Restrict CORS origins to trusted domains.
129. Use secure response headers for browser security.
130. Implement X-Content-Type-Options and X-Frame-Options.
131. Avoid exposing internal debug details in responses.
132. Use CSP to mitigate injected script risks.
133. Ensure file downloads use safe content dispositions.
134. Validate redirect URLs against a allow-list.
135. Avoid rendering user-controlled markup directly.
136. Enforce same-origin policies when appropriate.
137. Use secure content negotiation practices.
138. Remove unnecessary headers from responses.
139. Use TLS for all API responses.
140. Log all output transformation errors.

## 8. API Security
141. Require authentication on all API endpoints.
142. Use strong token mechanisms for API access.
143. Implement rate limiting on APIs.
144. Validate API requests for required fields.
145. Deny overly broad query parameters.
146. Use versioned APIs to manage changes.
147. Protect sensitive API payloads in transit.
148. Avoid returning excessive data in API responses.
149. Use OpenAPI/Swagger to document API behavior.
150. Validate API schema before deployment.
151. Apply parameterized queries in API data access.
152. Avoid API path guessing with opaque identifiers.
153. Monitor API traffic for anomalies.
154. Protect API management interfaces.
155. Secure webhooks and callback endpoints.
156. Enforce scope-based access controls.
157. Use mutual TLS for internal API communication if available.
158. Rotate API credentials regularly.
159. Validate JSON Web Tokens and signatures.
160. Implement API-level logging and audit trails.

## 9. Data Protection
161. Classify data by sensitivity level.
162. Encrypt sensitive data at rest.
163. Encrypt data in transit using TLS 1.2+.
164. Protect database backups with encryption.
165. Use hardware security modules for key storage.
166. Store secrets in a dedicated vault.
167. Minimize persistence of sensitive data.
168. Mask data in logs and error messages.
169. Use tokenization for payment data where possible.
170. Force access controls on data exports.
171. Audit data access and retrieval operations.
172. Review data retention and deletion policies.
173. Verify encryption key rotation processes.
174. Protect encryption keys from unauthorized access.
175. Ensure strong random number generation for keys.
176. Use appropriate key lengths for algorithms.
177. Limit access to decryption capabilities.
178. Validate data handling in third-party services.
179. Review data sharing with partners and vendors.
180. Confirm data classification is applied consistently.

## 10. Cryptography
181. Prefer standard, vetted cryptographic libraries.
182. Avoid custom crypto implementations.
183. Use AES-GCM or ChaCha20-Poly1305 for authenticated encryption.
184. Avoid deprecated algorithms like MD5 and SHA-1.
185. Validate TLS certificates and chain trust.
186. Use HMAC instead of insecure hashes for message integrity.
187. Protect private keys and secret material.
188. Enforce secure random generation for crypto operations.
189. Use key derivation functions for password storage.
190. Rotate cryptographic keys on schedule.
191. Avoid hard-coded cryptographic secrets.
192. Validate certificate pinning if used.
193. Review crypto parameter negotiation for weak ciphers.
194. Use secure default configurations for encryption.
195. Confirm key lengths meet current standards.
196. Protect data integrity with signatures or MACs.
197. Avoid insecure SSL/TLS versions and ciphers.
198. Use ECC or RSA key sizes appropriate for risk.
199. Document cryptographic design decisions.
200. Test cryptographic failover and recovery.

## 11. Logging, Monitoring, and Alerting
201. Log authentication and authorization events.
202. Capture security-relevant audit trails.
203. Protect log integrity and access.
204. Mask sensitive values in logs.
205. Store logs in a tamper-resistant system.
206. Monitor for suspicious login patterns.
207. Alert on repeated failed authentication attempts.
208. Track privilege escalations and admin changes.
209. Use centralized logging for distributed systems.
210. Correlate events across systems and services.
211. Test alerting and incident escalation paths.
212. Ensure logs are retained according to policy.
213. Review security alerts regularly.
214. Monitor for anomalous API usage.
215. Log and alert on suspicious file uploads.
216. Record changes to critical configuration.
217. Protect log storage from unauthorized access.
218. Audit access to sensitive logs.
219. Track privileged session activity.
220. Validate monitoring coverage for all critical components.

## 12. Infrastructure and Platform
221. Harden operating system images.
222. Apply security updates promptly.
223. Disable unused services and ports.
224. Use host-based firewalls for segmentation.
225. Protect management interfaces with MFA.
226. Limit physical and network access to production systems.
227. Use dedicated service accounts with minimal permissions.
228. Harden gateway and proxy servers.
229. Encrypt storage volumes containing sensitive data.
230. Audit infrastructure configuration changes.
231. Use infrastructure as code with security reviews.
232. Vet cloud provider IAM policies.
233. Protect metadata endpoint access in cloud environments.
234. Isolate development, staging, and production networks.
235. Use VPN or private networking for admin access.
236. Monitor infrastructure for unexpected changes.
237. Use secure boot and image signing where available.
238. Validate backup and restore security.
239. Use multi-zone or multi-region redundancy securely.
240. Review default settings in new infrastructure services.

## 13. DevSecOps and CI/CD
241. Scan source code for vulnerabilities before merge.
242. Enforce pull request and code review policies.
243. Validate dependencies and package signatures.
244. Use static code analysis in the pipeline.
245. Scan container images for known vulnerabilities.
246. Restrict pipeline secrets to least privilege.
247. Protect CI/CD environments from unauthorized access.
248. Use automated tests for security checks.
249. Prevent deployment of unapproved artifacts.
250. Validate infrastructure code before applying changes.
251. Audit pipeline execution logs.
252. Enforce branch protection rules.
253. Keep build agents and tooling updated.
254. Use ephemeral build environments when possible.
255. Secure deployment credentials and keys.
256. Review changes to sensitive deployment scripts.
257. Validate release artifacts for integrity.
258. Use strong authentication for pipeline access.
259. Scan IaC templates for insecure configurations.
260. Keep a rollback plan for releases.

## 14. Dependency and Supply Chain
261. Catalog all third-party libraries and components.
262. Use approved package sources.
263. Lock dependency versions in production builds.
264. Scan dependencies for known vulnerabilities.
265. Monitor for new vulnerability disclosures.
266. Remove unused or orphaned dependencies.
267. Verify checksums or signatures for packages.
268. Avoid transpiling insecure code into production.
269. Review open-source license and security history.
270. Audit transitive dependencies regularly.
271. Maintain a policy for dependency updates.
272. Use supply chain security tooling where possible.
273. Isolate build and package signing keys.
274. Validate pipeline dependencies before deployment.
275. Train developers on dependency hygiene.
276. Use reproducible builds when feasible.
277. Evaluate vendor security posture for SaaS dependencies.
278. Block dangerous package names or typosquatting.
279. Scan for dependency confusion risks.
280. Review third-party library runtime behavior.

## 15. Container Security
281. Use minimal container images.
282. Enforce image scanning before deployment.
283. Run containers as non-root users.
284. Disable unnecessary privileges in containers.
285. Use read-only filesystems where applicable.
286. Limit container capabilities to required functions.
287. Avoid storing secrets inside container images.
288. Use resource limits to prevent denial-of-service.
289. Isolate containers with network policies.
290. Audit container runtime configuration.
291. Keep container runtimes and orchestrators patched.
292. Validate health checks and readiness probes.
293. Use image provenance and signing.
294. Monitor container activity for anomalies.
295. Restrict host access from containers.
296. Review Kubernetes RBAC and network policies.
297. Use automated container compliance checks.
298. Separate build, test, and production container registries.
299. Enforce secure defaults in container orchestration.
300. Conduct periodic container escape assessments.

## 16. Cloud and Platform Security
301. Secure cloud accounts with MFA.
302. Enforce least privilege for cloud IAM roles.
303. Audit cloud configuration drift.
304. Encrypt cloud storage and secrets.
305. Protect cloud management interfaces.
306. Use cloud-native logging and monitoring.
307. Validate cloud network segmentation.
308. Restrict public exposure of cloud services.
309. Protect cloud metadata and instance metadata access.
310. Use secure endpoints for platform services.
311. Review cloud service provider shared responsibility guidance.
312. Apply security policies through cloud governance.
313. Use managed services only when security vetted.
314. Encrypt data both at rest and in transit in cloud services.
315. Use cloud workload identity where available.
316. Monitor billing anomalies as potential security signals.
317. Enforce cloud resource tagging for ownership.
318. Validate backups and snapshots are protected.
319. Use secure service account keys and certificates.
320. Conduct periodic cloud security configuration reviews.

## 17. Network Security
321. Segment networks based on trust levels.
322. Use firewalls to restrict traffic flows.
323. Protect remote access with strong authentication.
324. Monitor network traffic for suspicious patterns.
325. Use VPN or private networking for sensitive systems.
326. Enforce encryption on all network connections.
327. Restrict inbound access to necessary services.
328. Protect DNS and DHCP infrastructure.
329. Harden load balancers and reverse proxies.
330. Validate network device configurations.
331. Use IDS/IPS where appropriate.
332. Restrict lateral movement with microsegmentation.
333. Audit network topology changes.
334. Protect endpoints and web application gateways.
335. Use secure management plane access.
336. Enforce strong authentication for wireless access.
337. Monitor and protect against ARP spoofing.
338. Document network security zones and controls.
339. Use segmentation to isolate sensitive data flows.
340. Regularly test network defense controls.

## 18. Web Application Security
341. Validate all web requests on the server.
342. Use TLS for all browser traffic.
343. Protect against cross-site scripting.
344. Sanitize all user inputs rendered in pages.
345. Use secure cookies and session attributes.
346. Prevent open redirects and link injection.
347. Enforce proper content security policies.
348. Use secure headers for browser protection.
349. Validate and protect file upload endpoints.
350. Avoid exposing internal application details.
351. Maintain secure default configurations.
352. Use automated vulnerability scanning.
353. Review third-party scripts and widgets.
354. Enforce same-origin policies when needed.
355. Protect against CSRF in state-changing actions.
356. Limit browser caching of sensitive content.
357. Secure client-side code and libraries.
358. Validate dynamic route parameters safely.
359. Harden web server and application server settings.
360. Perform regular web application security testing.

## 19. Privacy and Data Protection
361. Identify personal data collected and processed.
362. Apply data minimization principles.
363. Use consent and transparency controls when required.
364. Protect privacy-sensitive data in all environments.
365. Maintain data retention and deletion policies.
366. Provide mechanisms for data subject rights.
367. Encrypt data used for analytics and reporting.
368. Use pseudonymization where appropriate.
369. Validate privacy requirements in third-party integrations.
370. Audit access to personal and sensitive data.
371. Document data flows for privacy reviews.
372. Use privacy impact assessments for new systems.
373. Ensure backups include data protection controls.
374. Limit access to data based on need to know.
375. Review data breach notification requirements.
376. Track consent and authorization changes.
377. Avoid unnecessary data replication.
378. Protect data export and shared feeds.
379. Use secure transfer mechanisms for data sharing.
380. Keep privacy documentation up to date.

## 20. Compliance and Reporting
381. Maintain evidence of security control implementation.
382. Map controls to applicable regulations.
383. Perform regular internal security audits.
384. Track remediation of identified issues.
385. Validate compliance with PCI, GDPR, and local laws.
386. Document exceptions and risk acceptance.
387. Use consistent methods for reporting findings.
388. Ensure remediation timelines are defined.
389. Prepare post-audit review briefings.
390. Monitor regulatory changes affecting the environment.
391. Maintain a central repository of security policies.
392. Review contracts for compliance obligations.
393. Confirm encryption and access controls meet standards.
394. Document testing and monitoring coverage.
395. Use templates for audit reports and findings.
396. Validate controls after significant application changes.
397. Maintain proof of training and awareness activities.
398. Track compliance status for critical systems.
399. Review third-party compliance evidence regularly.
400. Ensure corrective actions are completed and verified.

## 21. Testing and Validation
401. Include security tests in the CI pipeline.
402. Run static analysis on source code.
403. Perform dynamic application security testing.
404. Validate access controls with manual tests.
405. Test authentication and session workflows.
406. Use fuzzing for input validation coverage.
407. Confirm data encryption in transit and at rest.
408. Validate backup and restore procedures.
409. Perform penetration tests on production-like systems.
410. Review vulnerability scan results promptly.
411. Test incident detection and alerting.
412. Validate logging and monitoring coverage.
413. Use threat modeling to validate architecture.
414. Test failure modes and error handling.
415. Confirm secure deployment and rollback scenarios.
416. Validate third-party integration security.
417. Perform periodic compliance assessments.
418. Include usability reviews for security controls.
419. Validate policy enforcement in production.
420. Use red team exercises when appropriate.

## 22. Incident Response and Recovery
421. Maintain an incident response plan.
422. Define escalation paths for security events.
423. Keep an updated contact list for incident response.
424. Practice incident response through tabletop exercises.
425. Document incident detection and response procedures.
426. Validate forensic readiness for critical systems.
427. Protect evidence collection and chain of custody.
428. Review incident response metrics.
429. Maintain post-incident root cause analysis.
430. Update controls based on lessons learned.
431. Coordinate with legal and compliance teams.
432. Validate communication plans for breaches.
433. Test recovery procedures for critical services.
434. Ensure backups are available for disaster recovery.
435. Use immutable logs for incident analysis.
436. Track remediation progress after incidents.
437. Review incident response readiness quarterly.
438. Identify and document detection gaps.
439. Maintain a process for reporting incidents.
440. Use threat intelligence to improve response.

## 23. Third-Party and Supply Chain
441. Inventory all third-party services and components.
442. Assess vendor security posture before onboarding.
443. Validate third-party SLA security commitments.
444. Require security questionnaires for suppliers.
445. Monitor vendor security advisories and updates.
446. Review third-party access privileges regularly.
447. Enforce least privilege for external integrations.
448. Verify third-party incident response capabilities.
449. Validate data sharing controls with partners.
450. Test the security of embedded third-party components.
451. Use contracts to define security responsibilities.
452. Monitor for supply chain compromise indicators.
453. Review vendor change notifications.
454. Validate trusted sources for software dependencies.
455. Avoid unnecessary vendor reliance for critical systems.
456. Encrypt data exchanged with third parties.
457. Maintain remediation plans for vendor-related risks.
458. Evaluate the security of provided APIs and webhooks.
459. Ensure access revocation when relationships end.
460. Track third-party compliance evidence.

## 24. Documentation and Training
461. Document secure configuration settings.
462. Keep architecture and data flow diagrams current.
463. Publish security checklists for engineering teams.
464. Train developers on secure coding practices.
465. Conduct threat modeling workshops regularly.
466. Share incident learnings across teams.
467. Maintain playbooks for common security scenarios.
468. Document security review and approval workflows.
469. Publish guidance for secure dependency management.
470. Use a controlled process for security documentation updates.
471. Provide onboarding training for new staff.
472. Maintain a secure coding knowledge base.
473. Review training effectiveness periodically.
474. Document roles, responsibilities, and owners.
475. Keep recovery and incident playbooks accessible.
476. Update security policies after major changes.
477. Make security documentation easy to search.
478. Encourage reporting and feedback on security issues.
479. Track completion of security training activities.
480. Validate documentation against actual implementation.

## 25. Continuous Improvement
481. Review security metrics regularly.
482. Use root cause analysis to improve controls.
483. Track remediation closures and effectiveness.
484. Incorporate threat intelligence into planning.
485. Update security checklists for new technology.
486. Review external compliance and regulatory changes.
487. Conduct periodic security maturity reviews.
488. Solicit stakeholder feedback on security posture.
489. Improve tooling based on past findings.
490. Refresh security training content annually.
491. Reassess risk acceptance thresholds periodically.
492. Conduct regular tabletop incident exercises.
493. Use automation to reduce manual security gaps.
494. Maintain a schedule for security audits.
495. Review architecture decisions for evolving risks.
496. Benchmark controls against industry best practices.
497. Track dependencies and supply chain risk continuously.
498. Document continuous improvement initiatives.
499. Validate secure defaults across new deployments.
500. Maintain a culture of security ownership and accountability.
