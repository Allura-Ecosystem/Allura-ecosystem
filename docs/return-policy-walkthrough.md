# Follow a return policy from review to recall

A fictional support team changes its return window from 14 days to 30. This 60-second walkthrough uses the real Allura Memory dashboard against a local test instance with synthetic records and identities.

[![Watch the walkthrough. The Allura review queue shows the proposed 30-day policy and its source note.](images/return-policy-walkthrough.png)](https://raw.githubusercontent.com/Allura-Ecosystem/Allura-ecosystem/main/docs/return-policy-walkthrough.mp4)

[Open or download the captioned MP4](https://raw.githubusercontent.com/Allura-Ecosystem/Allura-ecosystem/main/docs/return-policy-walkthrough.mp4)

| Time | What happens |
| --- | --- |
| 0:00 | A reviewer opens the proposed 30-day policy and checks the source note. |
| 0:15 | The reviewer approves the correction. The dashboard displays the server receipt. |
| 0:30 | A separately authorized user asks, “How long do I have to send an unused item back?” Search shows the approved 30-day version. |
| 0:45 | The Memory Map displays the earlier 14-day version and the supersession link. |

## Run the verification from source

Follow the [developer setup guide](developer-setup.md#run-the-docker-backed-tests) through the Docker, Chromium, and model prerequisites. From `Allura_Memory/foundation/` run the database and browser suite.

```sh
bun run test:db
```

In a passing run, look for these results. The regression suite uses its own fictional fixtures.

- **Packaged workflow** checks that an independent reviewer approves the exact version and an authorized client retrieves the current version. A default lookup for the old version returns `not_found`. An explicit historical lookup returns it as `superseded`. [Packaged workflow test](https://github.com/Allura-Ecosystem/Allura_Memory/blob/17f07a13470b388e1e6aa99dac795ef95e4e6fe7/foundation/tests/core-release.test.ts)
- **Memory Map** checks that opening the graph starts with the current version and that opting into history exposes the supersession relationship. [Browser graph test](https://github.com/Allura-Ecosystem/Allura_Memory/blob/17f07a13470b388e1e6aa99dac795ef95e4e6fe7/foundation/tests/dashboard-graph-browser.test.ts)

The full product CI run at the revision used in the walkthrough passed. The retrieval evaluation covers paraphrases, empty results, and historical results on controlled fixtures. [Revision CI](https://github.com/Allura-Ecosystem/Allura_Memory/actions/runs/50664909302) · [Retrieval evaluation](https://github.com/Allura-Ecosystem/Allura_Memory/blob/17f07a13470b388e1e6aa99dac795ef95e4e6fe7/foundation/tests/retrieval-evaluation.test.ts)

## Try a search from an enrolled client

On an isolated instance with the reviewed sample policy indexed, use the packaged CLI with an authorized client. Follow the [client guide](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/consumer-package/README.md) to install the package and supply its workspace and endpoint through your approved credential setup.

```sh
allura-memory memory_search <<'JSON'
{"query":"How long do I have to send an unused item back?","status":"approved","limit":5}
JSON
```

In the populated sample workspace, the current result should say that unused items can be returned within 30 days of delivery. To inspect the 14-day version, open the Memory Map and select **Include graph history**.
