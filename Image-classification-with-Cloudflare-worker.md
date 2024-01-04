```
time curl -X POST -d '["https://vearutop.p1cs.art/thumb/1200w/20ceyblgmdbgp.jpg","https://vearutop.p1cs.art/thumb/1200w/211s0s5scopys.jpg","https://vearutop.p1cs.art/thumb/1200w/mmv192t896ap.jpg"]' https://image-classification-<redacted>.workers.dev/
```

```json
{"https://vearutop.p1cs.art/thumb/1200w/20ceyblgmdbgp.jpg":[{"label":"SKI","score":0.256393700838089},{"label":"SHOVEL","score":0.16445885598659515},{"label":"ALP","score":0.12972982227802277},{"label":"SNOWPLOW","score":0.05773426219820976},{"label":"POLE","score":0.052502892911434174}],"https://vearutop.p1cs.art/thumb/1200w/mmv192t896ap.jpg":[{"label":"FOUNTAIN","score":0.09061157703399658},{"label":"PERFUME","score":0.07229229807853699},{"label":"WATER BOTTLE","score":0.0510970875620842},{"label":"CANDLE","score":0.05095293000340462},{"label":"BELL COTE","score":0.027418358251452446}],"https://vearutop.p1cs.art/thumb/1200w/211s0s5scopys.jpg":[{"label":"ABACUS","score":0.8225130438804626},{"label":"ACCORDION","score":0.020957225933670998},{"label":"PURSE","score":0.014643496833741665},{"label":"SHIELD","score":0.011224973015487194},{"label":"BIRDHOUSE","score":0.010890256613492966}]}
real	0m3.005s
user	0m0.017s
sys	0m0.014s
```

```javascript
import { Ai } from './vendor/@cloudflare/ai.js';

export default {
  async fetch(request, env) {
    const ai = new Ai(env.AI);
    const images = await request.json()

    var response = {};

    const process = async function(url) {
      const imageResponse = await fetch(url);
      const blob = await imageResponse.arrayBuffer();
  
      const inputs = {
        image: [...new Uint8Array(blob)]
      };
  
      response[url] = await ai.run('@cf/microsoft/resnet-50', inputs);
    }

    var promises = [];

    for (var i in images) {
      const url = images[i];
      promises.push(process(url));
    }

    for (const i in promises) {
      await promises[i]
    }

    return Response.json(response);
  }
};
```