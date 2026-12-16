---
layout: privacy
app: AppName
effective_date: 2026-01-01      # set to the day this policy is first published or changed
storage: device                 # device = data stays on the phone; icloud = synced via the user's iCloud (CloudKit)
                                # device_optional_services = on the phone, plus third_parties the user turns on
sharing: false                  # true if users can share items with others via iCloud
collects_data: false            # true ONLY if any user data is sent to the developer or a third party
permissions: []                 # e.g.  - name: Camera
                                #         why: to scan barcodes. Photos are not saved or sent anywhere.
third_parties: []               # e.g.  - name: Open-Meteo
                                #         purpose: weather forecasts (sends your approximate location)
                                #         policy: https://open-meteo.com/en/terms
---
