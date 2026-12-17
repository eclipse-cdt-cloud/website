+++
fragment = "config"

# Eclipse Foundation Cookie Consent Banner, rendered into <head> on every page.
# The script shows the banner and stores the choice in the
# eclipse_cookieconsent_status cookie ("allow" once accepted).
# Trackers must wait for that cookie, see layouts/partials/fragments/cloudflare.html.
[[config]]
  type = "css"
  block = true
  html = """<!-- Eclipse Foundation Cookie Consent Banner -->
<link rel="stylesheet" type="text/css" href="https://www.eclipse.org/eclipse.org-common/themes/solstice/public/stylesheets/vendor/cookieconsent/cookieconsent.min.css"/>
<script src="https://www.eclipse.org/eclipse.org-common/themes/solstice/public/javascript/vendor/cookieconsent/default.min.js"></script>"""
+++
