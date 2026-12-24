# Deploy TorrOS to GitHub Pages

The [source repository](https://github.com/AndroidDoctorr/androiddoctorr.github.io) is a GitHub **user site**. Its default address is `https://androiddoctorr.github.io/`, so Vite's `base: '/'` is correct for both that URL and a custom hostname at its root. The [Pages workflow](../.github/workflows/deploy-pages.yml) runs `npm ci`, builds in Pages mode, uploads `dist/`, and deploys to the `github-pages` environment. Do not commit `dist/` or switch to a `gh-pages` branch to run this workflow.

## 1. Build and preview locally

Use Node 24 for local checks. The workflow currently specifies Node 20; the locked Vite toolchain needs at least Node 20.19 on that release line. Align CI with the Node version used to verify the site when doing the release cleanup.

```powershell
npm.cmd ci
npm.cmd run lint
npm.cmd run build:pages
npm.cmd run preview
```

`.cmd` avoids unsigned `npm.ps1` policy issues on Windows. In other shells, use `npm`. Open the URL Vite prints. Test Start, a project with screenshots, Employment History, Education, contact, and music playback. Resize to a phone width or test on a device. Check `dist/index.html`, `dist/robots.txt`, and `dist/sitemap.xml` for the expected hostname. If deploying to the default address, the generated URL should be `https://androiddoctorr.github.io/`.

## 2. Publish from Actions

1. In GitHub, open [Settings → Pages](https://github.com/AndroidDoctorr/androiddoctorr.github.io/settings/pages) and select **GitHub Actions** as the source under **Build and deployment**.
2. Push the approved source changes to `main`, or go to [Actions](https://github.com/AndroidDoctorr/androiddoctorr.github.io/actions), select **Deploy to GitHub Pages**, and run it manually from `main`. Manual dispatch needs the workflow on the default branch.
3. Check both jobs. **Build** should upload `dist` with `index.html` at its root. **Deploy** should succeed and publish a URL in the `github-pages` environment. Confirm it deployed the intended commit.
4. Open the published URL. If a custom domain is already configured, GitHub may redirect the `github.io` URL to it. Check the redirect and destination independently.

If the default URL returns **404**, check the latest deployment, the Pages source, and the URL reported by Settings before changing DNS. If the run failed, start with the first failed step. For a build that passed but deploy failed, check Pages enablement and the `github-pages` environment's branch rules. If the page loads blank or assets return 404, inspect browser network errors and confirm the workflow used `build:pages` and uploaded `dist/`, with `base: '/'` for this repository.

## 3. Connect the custom domain through GoDaddy

Use the real domain in place of `example.com` below. First check which nameservers are authoritative; if GoDaddy is only the registrar, edit DNS with the provider serving those nameservers.

1. Choose one primary hostname, either the apex (`example.com`) or `www.example.com`. In GitHub **account settings → Pages**, follow [Verify your custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages) and add the TXT record GitHub gives you. Keep that TXT record. In the **repo's Settings → Pages**, set the primary hostname under **Custom domain** before pointing the web records to GitHub.
2. In [GoDaddy DNS](https://www.godaddy.com/help/manage-dns-records-680), use the records below if you want both apex and `www` served:
   - Add four `A` records for host `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - Add one `CNAME` for host `www` pointing to `androiddoctorr.github.io`. Enter a hostname only, not a URL or a repository path.
   - Remove only conflicting web records or GoDaddy forwarding for these hosts. For the apex, remove stale `AAAA` records or use GitHub's documented IPv6 values alongside the `A` records. Leave unrelated MX, TXT, and subdomain records alone. If using only another subdomain, set its `CNAME` to `androiddoctorr.github.io` and do not change unrelated apex records.
3. Wait for the Pages DNS check and certificate, then enable **Enforce HTTPS**. With both apex and `www` correctly configured, GitHub Pages redirects the alternate hostname to the chosen primary. DNS and certificate changes can take up to 24 hours.

For this Actions publishing source, the domain is set in Pages settings. A repository `CNAME` file is neither required nor used. See [GitHub's custom-domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) for current DNS values.

### Verify DNS and the published URLs

```powershell
Resolve-DnsName example.com -Type NS -DnsOnly
Resolve-DnsName example.com -Type A -DnsOnly
Resolve-DnsName www.example.com -Type CNAME -DnsOnly
curl.exe -IL https://androiddoctorr.github.io/
curl.exe -IL https://example.com/
curl.exe -IL https://www.example.com/
```

The two custom hostnames should end up at the chosen primary URL with a valid TLS certificate. If the DNS records look right but the Pages check is pending, check authoritative DNS and any conflicting forwarding or IPv6 records before making more changes.

## 4. Set the canonical URL and rebuild

Changing the custom domain in GitHub does not change the built SEO URLs. Set the public `VITE_SITE_URL` in the tracked `.env.pages` (used by `vite build --mode pages`) to the chosen HTTPS origin with **no trailing slash**, for example `VITE_SITE_URL=https://example.com`. Keep that file for public configuration only. Commit the change and rebuild through Actions. Confirm canonical, Open Graph, social image, `robots.txt`, and `sitemap.xml` all use the primary hostname, and verify that the social image and real site assets load there.
