# Blockwander: Google Play publishing package (draft, nothing submitted)

Privacy policy URL (for the Play listing): https://mahmoudfarag11122.github.io/blocks-puzzle/privacy.html

## 1. Store listing (English)
App name (max 30 chars): Blockwander
Short description (max 80 chars): Drop jelly blocks, clear lines and wander through 6 colorful worlds.
Full description (max 4000 chars):

Blockwander is a relaxing block puzzle with a squishy jelly feel.

Drag colorful blocks onto the 8x8 board and fill rows and columns to clear them. Chain clears for combos, build streaks and chase a new best score.

WHAT YOU GET
- Classic endless mode: play as long as you can
- A level map that travels through 6 worlds (Paris, Egypt, Jungle, Ocean, Space, Japan), with a goal on each level
- Satisfying jelly blocks, smooth drag-and-drop and clear animations
- Helpers when you are stuck: Undo, Rotate, Hint and Extra Move (bought with coins you earn)
- Daily reward and coins you earn in the game
- Sound effects, music and haptics, each with a simple on/off toggle
- A local leaderboard to beat your own best
- Works offline. No account, no sign-up, no data collected

Easy to learn, hard to put down. Take a break, drop a few blocks, and wander on.

## 2. Store listing (Arabic)
App name: Blockwander
Short description: اسحب مكعبات الجيلي، امسح الصفوف، وسافر عبر عوالم ملونة.
Full description:

بلوكواندر لعبة ألغاز مكعبات مريحة بإحساس الجيلي الطري.

اسحب المكعبات الملونة إلى لوحة 8×8 واملأ الصفوف والأعمدة لتمسحها. اعمل سلسلة مسحات للحصول على كومبو وحاول تكسر رقمك القياسي.

ماذا تجد في اللعبة
- الوضع المفتوح: العب لأطول وقت ممكن
- خريطة مراحل عبر 6 عوالم (باريس، مصر، الغابة، المحيط، الفضاء، اليابان)، ولكل مرحلة هدف
- مكعبات جيلي ممتعة وسحب وإفلات سلس وحركات مسح جميلة
- أدوات مساعدة: تراجع، تدوير، تلميح، وحركة إضافية بالعملات
- مكافأة يومية وعملات تكسبها داخل اللعبة
- مؤثرات صوتية وموسيقى واهتزاز، ولكل منها زر تشغيل وإيقاف
- لوحة متصدرين محلية لتتحدى نفسك
- تعمل بدون إنترنت، بدون تسجيل حساب، ولا نجمع أي بيانات

سهلة التعلم وصعب تتركها. خد استراحة، ارمِ بعض المكعبات، وكمّل رحلتك.

Feature list checked against the game code (index.html): Undo, Rotate, Hint, Extra Move (40 coins), 6 worlds, Endless and Levels modes, daily reward, sound/music/haptics toggles, local leaderboard. Draft text for him to approve.

PLAY REVIEW RISK: the game still has placeholder buttons 'Watch ad to continue', 'Remove ads', 'Remove ads and unlock all themes' and 'Restore purchase'. They are fake (no real ads or billing). Shipping fake purchase/ad buttons can trigger a policy rejection or confuse users. Before publishing: either hide them or wire real AdMob/billing. Also the Data safety and 'Contains ads' answers must match whatever ships.

## 3. Graphics (files attached to the report)
- icon_512.png (512x512, 32-bit PNG)
- feature_graphic_1024x500.png
- phone screenshots: 1080x1920 (Play wants at least 2, up to 8)

## 4. Signing and build plan
- Format: Google Play needs an Android App Bundle (.aab) for new apps. Built: blockwander-release.aab.
- Package name (appId): com.farag.blocks. It becomes permanent the day the app is created in Play Console. It can never be changed after. I kept it so existing test installs keep updating. Change it BEFORE the first upload if he wants a different one (e.g. com.mahmoudfarag.blockwander).
- Play App Signing: recommended and the default for new apps. Google holds the real app-signing key. He only keeps an UPLOAD key. If the upload key is lost, the account owner can ask Google support for a reset (Google help page: support.google.com/googleplay/android-developer/answer/9061737). Without Play App Signing, a lost key means the app can never be updated.
- Update-in-place problem: all APKs I sent so far are signed with my TEST key. Play will re-sign the store version with Google's key, so a phone with my test APK will NOT update to the Play version: he must uninstall first (progress is lost). Same if he installs a new APK signed with a different key.
- Upload key: generated (blockwander-upload.jks, RSA 2048, 10,000 days). Where it is kept: only in my private working storage, which is temporary and not backed up. It is NOT in GitHub and the password is not in any chat. For real publishing he should generate his own upload key (or I generate it with him at that time) and store the .jks file plus the password in at least two private places (e.g. password manager plus an offline copy). Never commit it to GitHub.
- Target API: Google's page (support.google.com/googleplay/android-developer/answer/11926878) says from Aug 31, 2026 new apps and updates must target Android 16 (API 36). The app now targets 36 (was 35). Not yet tested on a real Android 16 device.

## 5. Data safety (draft answers)
- Does the app collect or share any required user data types? No.
- Is all data encrypted in transit? Not applicable (no data transmitted).
- Can users request data deletion? Not applicable (nothing collected; local data deleted on uninstall).
- Privacy policy URL: the page above.
- If real AdMob ads are added later, the answers change (ads SDK collects device IDs). Must be redone then.
- Official guidance: support.google.com/googleplay/android-developer/answer/10787469

## 6. Content rating (draft answers for the IARC questionnaire in Play Console)
Category: Game. Violence: none. Blood: none. Sexual content: none. Profanity: none. Controlled substances: none. Gambling or simulated gambling: none (no real or simulated betting; rewards are only in-game coins). User-to-user communication or user-generated content: none. Shares location: no. Digital purchases: none now. Expected outcome: lowest age tier. The rating is assigned by IARC from his answers, not by me.
- Official guidance: support.google.com/googleplay/android-developer/answer/9859655

## 7. Only he can do these
1. Create the Play Console developer account with his own Google account. Registration fee: Google's page lists a one-time US$25 (verified on support.google.com/googleplay/android-developer/answer/6112435; re-check the fee in his currency at signup). Card must be in his legal name, prepaid not accepted.
2. Identity verification (government ID, possibly more). Personal accounts must also verify access to an Android device with the Play Console mobile app.
3. New personal accounts (created after Nov 13, 2023) must run a closed test with at least 12 testers opted in continuously for 14 days before applying for production access (support.google.com/googleplay/android-developer/answer/14151465). He needs 12+ real people with Android phones.
4. Pick the final app name and developer name shown on the store (name check is not a guarantee, Play checks at publish).
5. Add a contact email to the privacy policy and store listing.
6. AdMob: his own AdMob account (separate sign-up, payments profile and tax info; fees and payout rules to verify on Google AdMob pages). Needed only for real ads. I have not set it up.
7. Billing or in-app purchases: needs a Play payments profile and merchant setup, to verify on Google pages. Not in the app today.
8. Press the final Publish buttons. Nothing is submitted by me.
