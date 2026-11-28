# HypeDrop

**Brands bid in real time for the most intense seconds of a concert.**
The hype score predicts the drop a few seconds ahead, a live auction picks a sponsor, and the winning brand lights up the LED wall exactly on the peak.

**Live demo:** https://dav10andr.github.io/hypedrop/

![HypeDrop: the winning brand on the LED wall, announced by the island at the top of the stage](docs/hypedrop.png)

Built as a prototype for **HACKSTAGE 2026** (Bucharest), Brand Partnerships track.

## The idea

At a festival, sponsors usually buy a logo on the screens for the whole night, whether anyone is watching or not. HypeDrop sells something that is not sold today: the peak moments.

- **The festival** turns one concert into several sellable moments instead of one fixed package.
- **The sponsor** pays only for moments that actually happen, at the hype level it asked for, and gets proof of each one: a screenshot, the time and the score.
- **The artist** gets a 20% cut of every moment and decides how many moments are sold and which songs stay sponsor-free.

## How it works

1. **Hype score.** A 0 to 1 score of how intense the moment is.
2. **Prediction.** The peak is announced before it arrives, so the auction can run in time.
3. **Live auction.** Each brand sets its rules in advance: minimum hype, maximum bid, budget and a cap on moments. The winner pays the second-highest bid plus 10 € (a second-price auction).
4. **Artist rules.** A cap on sponsored moments per concert, a floor price, and an option to keep ballads sponsor-free.
5. **Activation and proof.** The brand appears on the LED wall on the drop, a screenshot is saved, and a sponsor report fills in live, exportable as CSV.

![Hype score and the live auction](docs/hypedrop-auction.png)

## What is real and what is simulated

Being precise about this, because it matters:

| Part | Status |
| --- | --- |
| Demo concert | A simulated 96-second set. The hype curve and the prediction (6 seconds before each drop) come from the set's structure. |
| Your own concert clip | Real. The hype score is computed live in the browser from bass energy, spectral flux (sudden changes in sound) and on-screen motion. |
| Auction, artist rules, report | Real logic, running in the page. |
| LED wall, brands | Simulated. The four brands are fictional. |

A full version would read the sound desk, stage cameras and the real setlist, trigger the actual LED screens, lights and the festival app (for example a promo code valid for 60 seconds), and handle invoicing to brands and payouts to artists.

## Related work

Measuring crowd emotion for sponsors already exists in sports. Paris Saint-Germain and CrowdIQ built an Atmosphere Index from crowd noise and movement to find the emotional spikes that suit sponsor activations, and Snaptivity uses stadium sensors to predict crowd spikes and capture them as sponsor content. HypeDrop takes that signal to concerts and festivals and turns each peak into a live auction, with the artist setting the rules and taking a share.

## Run it

No build step and no dependencies. Open `index.html` in a browser, or visit the live demo. Chrome on desktop works best.

**Tech:** HTML, CSS and vanilla JavaScript, Canvas 2D for the stage and the chart, Web Audio `AnalyserNode` for live audio analysis, and CSS spring easing for the motion.

## Second prototype: Aftermovie AI

**Live demo:** https://dav10andr.github.io/hypedrop/aftermovie/

Upload 3 clips from a festival. The page finds the most intense 3 seconds of each one (by motion and brightness), cuts them to a beat into a 14-second vertical film, and adds a native sponsor moment ("your moment at the brand's zone"). Everything runs locally in the browser and the clips are not uploaded anywhere. The film is recorded with `MediaRecorder` and can be downloaded.

![Aftermovie AI](docs/aftermovie.png)

## Pe scurt, în română

HypeDrop vinde în timp real secundele de vârf ale unui concert. Scorul de hype anunță drop-ul înainte să vină, brandurile licitează după regulile lor, iar câștigătorul apare pe ecranul LED exact pe vârf. Artistul primește 20% din fiecare moment și își setează limitele. În demo, concertul e simulat. Cu un clip propriu, hype-ul se calculează live din sunet și mișcare.

## License

MIT
