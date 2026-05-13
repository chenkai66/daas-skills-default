---
name: cas-website
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with Certificate Management Service 网站代理安全 (Website Proxy Security), including errors when enabling HTTPS proxy, domain conflicts with existing security or acceleration services, and configuration failures. It covers error messages like "This domain name is already in use", explains why such errors occur, and provides actionable steps to resolve them using built-in features of integrated services like WAF, Anti-DDoS, or CDN. The guide also includes verification methods and answers to frequently asked diagnostic questions.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,故障,报错,失败,website proxy HTTPS,domain already in use,proxy configuration,HTTPS proxy,证书管理,网站代理,域名冲突,安全服务,加速服务,WAF,CDN,Anti-DDoS,配置失败,启用HTTPS,代理安全
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查SSL/TLS证书问题](../../intent/cas-troubleshoot-issues/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Certificate Management Service 网站代理安全 (Website Proxy Security) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Domain already in use when enabling website proxy HTTPS | Error message: `This domain name is already in use` | High | Use the HTTPS proxy feature of the existing security/acceleration service instead |
| Attempting to enable website proxy HTTPS on a protected domain | User cannot activate Website Proxy HTTPS despite valid certificate | Medium | Do not enable Website Proxy HTTPS if domain is already under WAF, Anti-DDoS, or CDN |
| Misconfigured proxy due to service overlap | Conflicting proxy settings causing traffic routing issues | Medium | Rely on the native HTTPS capabilities of the primary security or acceleration service |

## 问题详解 (Problem Details)

### Problem 1: Domain Already in Use When Enabling Website Proxy HTTPS

**症状 (Symptoms)**
- Error message: `This domain name is already in use`
- Behavior: The user attempts to enable Website Proxy HTTPS for a domain but the operation fails immediately
- Context: This typically occurs when the domain is already associated with another Alibaba Cloud service that provides proxy-based protection or acceleration

**原因 (Root Cause)**
- The domain is already registered with a proxy-based security or acceleration service such as Web Application Firewall (WAF), Anti-DDoS Pro/Premium, or Content Delivery Network (CDN)
- Enabling Website Proxy HTTPS on such domains would create conflicting proxy layers, potentially bypassing or weakening the existing security protections

**解决方案 (Solution)**
1. Identify which service is currently managing the domain:
   - Check your WAF console for domain associations
   - Review Anti-DDoS Pro/Premium instance configurations
   - Verify CDN domain list in the CDN console
2. Instead of enabling Website Proxy HTTPS, configure HTTPS directly within the active service:
   - For **WAF**: Upload your SSL certificate in the WAF console under *SSL Certificates* and enable HTTPS in the domain settings
   - For **Anti-DDoS**: Use the built-in HTTPS proxy feature in the Anti-DDoS instance configuration
   - For **CDN**: Enable HTTPS in the CDN domain management page and bind your certificate there
3. Do not attempt to enable Website Proxy HTTPS for this domain — it is intentionally blocked to preserve security integrity

**验证 (Verification)**
- Navigate to the relevant service console (WAF/CDN/Anti-DDoS) and confirm that HTTPS is enabled for the domain
- Test access to `https://your-domain.com` — it should load without certificate warnings
- Attempting to re-enable Website Proxy HTTPS should still show the same error, confirming the system is working as designed

### Problem 2: Attempting to Enable Website Proxy HTTPS on a Protected Domain

**症状 (Symptoms)**
- User has a valid SSL certificate issued by Certificate Management Service
- The "Enable Website Proxy HTTPS" option appears available but fails upon activation
- No explicit error beyond generic failure notification (in some UI versions)

**原因 (Root Cause)**
- The domain is already fronted by a service that acts as a reverse proxy (e.g., WAF, CDN), which terminates TLS connections
- Certificate Management Service detects this configuration and blocks redundant or conflicting proxy setup
- This is a protective measure to prevent misrouting or security gaps

**解决方案 (Solution)**
1. Confirm domain protection status:
   ```bash
   # Not applicable via CLI; must check via web console
   ```
2. Go to the **Certificate Management Service** console
3. Locate your certificate and note the domain
4. Instead of using "Website Proxy HTTPS", go to the **WAF**, **CDN**, or **Anti-DDoS** console where the domain is configured
5. In that service’s domain settings, bind the certificate from Certificate Management Service and enable HTTPS there

**验证 (Verification)**
- In the WAF/CDN/Anti-DDoS console, the domain should show "HTTPS: Enabled"
- SSL Labs test (https://www.ssllabs.com/ssltest/) should show a valid certificate chain
- Certificate Management Service will show the certificate as "In Use" by the respective service

### Problem 3: Misconfigured Proxy Due to Service Overlap

**症状 (Symptoms)**
- Intermittent connection timeouts or 5xx errors after attempting manual proxy configuration
- Mixed content warnings or certificate mismatches
- Traffic not passing through expected security layers

**原因 (Root Cause)**
- User attempted to layer Website Proxy HTTPS on top of an existing proxy service, creating a double-proxy scenario
- This leads to request loops, header corruption, or TLS termination at the wrong layer

**解决方案 (Solution)**
1. Disable any custom proxy rules or Website Proxy HTTPS attempts for the domain
2. Ensure only **one** service acts as the frontend proxy:
   - If using WAF, let WAF handle all TLS termination
   - If using CDN, configure HTTPS in CDN and point DNS to CDN endpoints
3. Update DNS records to point directly to the chosen service (e.g., WAF CNAME, CDN domain)
4. Remove any redundant proxy configurations in Certificate Management Service

**验证 (Verification)**
- Run a `curl -I https://your-domain.com` and check response headers for service identifiers (e.g., `Server: Tengine` for CDN, `WAF` headers)
- Confirm no duplicate `X-Forwarded-For` or proxy-related headers are stacked
- Monitor traffic in the primary service console to ensure all requests are logged there

## 常见问题 (FAQ)

**Q: Why can't I enable Website Proxy HTTPS for my domain even though I own it and have a valid certificate?**  
A: Your domain is likely already protected by another Alibaba Cloud service such as WAF, Anti-DDoS, or CDN. These services provide their own HTTPS proxy functionality, and enabling Website Proxy HTTPS would create a conflict. Use the HTTPS feature within the existing service instead.

**Q: How do I check which service is currently managing my domain's traffic?**  
A: Review your DNS records to see which CNAME or A record your domain points to. Then cross-check with the domain lists in the WAF, CDN, and Anti-DDoS consoles. The service whose endpoint matches your DNS target is the active proxy.

**Q: Can I use Certificate Management Service certificates with WAF or CDN?**  
A: Yes. Certificates issued or uploaded to Certificate Management Service can be deployed directly in WAF, CDN, and Anti-DDoS consoles. Navigate to the SSL/TLS settings of those services and select your certificate from the available list.

**Q: What should I do if I no longer want to use WAF/CDN but need Website Proxy HTTPS?**  
A: First, remove the domain from the WAF/CDN/Anti-DDoS service and update your DNS to point directly to your origin server. After propagation (may take minutes to hours), you can then enable Website Proxy HTTPS in Certificate Management Service.

**Q: Does disabling Website Proxy HTTPS affect my certificate validity?**  
A: No. The certificate remains valid regardless of proxy configuration. Website Proxy HTTPS is only a deployment method; the certificate itself is independent and can be used elsewhere.