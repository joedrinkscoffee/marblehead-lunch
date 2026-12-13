# Marblehead Lunch (Alexa skill)

Answers "What's for school lunch in Marblehead?" for any of the five Marblehead public schools (Brown, Glover, Village, Veterans Middle, and the High School), using the live menus on schoolnutritionandfitness.com.

Ask for a school and a day, for example "what's for lunch at Glover tomorrow". If you don't name a school, Alexa asks which one.

## How it gets the menu
1. Each school's lunch menu has a permanent **menu type** id (in `lambda/menu.js`).
2. `menutypeController.php/show?_id=<menuType>` lists that school's monthly menus; we pick the current month.
3. A GraphQL call to `api.schoolnutritionandfitness.com/graphql` returns that month's items by day.
4. Alexa reads the day's menu exactly as the published calendar shows it, then ends. Always-available items the district hides from the calendar (milk, bagel, sun butter, daily sandwich) are left out.

## Where the code runs: Cloudflare Workers (free)
Amazon is retiring Alexa-hosted skills: no new ones since December 8, 2026, and existing ones must move to self-hosting by March 2027 ([Amazon's notice](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/alexa-hosted-skills-create.html#unhosting)). So the skill's code now runs as a Cloudflare Worker, and the Alexa skill just points at it over HTTPS. [`worker/dist/worker.js`](worker/dist/worker.js) is a single file you paste into Cloudflare; it behaves exactly like `lambda/` (one answer from the calendar items, then it ends).

### Move an existing Alexa-hosted skill (keeps the same skill, name and voice model)
1. Sign up at https://dash.cloudflare.com (free plan). Go to **Workers & Pages > Create > Create Worker**, start from "Hello World", name it `marblehead-lunch`, and click **Deploy**.
2. Click **Edit code**, delete everything, paste the whole of [`worker/dist/worker.js`](worker/dist/worker.js), and click **Deploy**. Copy the Worker URL (like `https://marblehead-lunch.<you>.workers.dev`). Opening it in a browser should show "Marblehead Lunch skill endpoint".
3. In the Alexa console (https://developer.amazon.com/alexa/console/ask), on the skill list, click **Copy Skill ID** under "Marblehead Lunch".
4. Back in Cloudflare, open the Worker's **Settings > Variables and Secrets**, click **Add**, name `SKILL_ID`, paste the skill id as the value, and **Deploy**. This makes the Worker answer only your skill.
5. In the Alexa console, open the skill. Optional backup: **Code** tab > **Download Skill**.
6. **Build > Endpoint**: choose **HTTPS**, paste the Worker URL under Default Region, for the certificate pick "My development endpoint is a sub-domain of a domain that has a wildcard certificate from a certificate authority", and click **Save Endpoints**.
7. **Test** tab: make sure testing is set to "Development", then type "ask marblehead lunch what's for lunch at brown tomorrow". Then try it out loud on an Echo.

The skill id, name, interaction model and any Alexa app Routines stay as they are. The skill keeps no S3 or DynamoDB data, so there is nothing else to move, and a development skill doesn't need certification. If something fails, the Worker's **Logs** tab in Cloudflare shows each request.

### Start a new skill from scratch
1. Do steps 1 and 2 above.
2. In the Alexa console, **Create Skill**: name "Marblehead Lunch", English (US), **Other > Custom**, hosting **Provision your own**, template "Start from scratch".
3. **Build > Interaction Model > JSON Editor**: paste `skill-package/interactionModels/custom/en-US.json`, **Save**, **Build skill**.
4. Do steps 3, 4, 6 and 7 above.

Development skills work right away on every Echo on that Amazon account. No publishing needed for your household.

### Updating the code later
Edit `lambda/menu.js` or `worker/worker.js`, rebuild the single file with `npx esbuild worker/worker.js --bundle --format=esm --platform=neutral --external:https --outfile=worker/dist/worker.js`, and paste it into the Worker editor again (or run `npx wrangler deploy` from `worker/`).

## Saying it naturally
Custom skills need their name in the phrase: "Alexa, ask Marblehead Lunch what's for lunch at Village tomorrow." To shorten that for your own household, make an Alexa app **Routine**: for example, when you say "what's for lunch tomorrow", the action is **Customized > "ask marblehead lunch what's for lunch at village tomorrow"** (use your own kids' school).

## Options
- If no school is said, Alexa asks which one. (Optional: add a Worker variable `DEFAULT_SCHOOL` set to `brown`, `glover`, `village`, `vets`, or `high` to skip that question.)
- If no day is said, it answers for today before 1 PM and for tomorrow after.

## Try it locally
```
cd lambda && npm install && npm test
node try.js glover 2026-11-13
```
(In a proxied sandbox, prefix with `NODE_USE_ENV_PROXY=1`.)

## Notes
- `lambda/` is the original Alexa-hosted (Node.js 16) version. The Worker reuses `lambda/menu.js`, so keep that file free of Node-only dependencies; it uses `fetch` and only falls back to Node's `https` module on old Node.
