# ALMAS — 6th Generation Flight Simulator

> **Play / اجرا:** Open [`almas_flight_sim_world_v8.html`](almas_flight_sim_world_v8.html) in a modern browser (WebGL supported). No installation or server is required.  
> فایل [`almas_flight_sim_world_v8.html`](almas_flight_sim_world_v8.html) را در مرورگر مدرن باز کنید؛ نیازی به نصب یا سرور نیست.

## V9 — ADVANCED TACTICAL FLIGHT & OPEN WORLD EXPANSION
### Technical Development and Game Design Specification

## 1. Main Development Objective

Transform ALMAS V8 into a more advanced, realistic, and immersive sixth-generation fighter flight simulator.

The new version must expand the existing flight simulation, tactical missions, combat systems, open-world environment, aircraft carrier operations, and visual effects.

**CRITICAL REQUIREMENT:** Preserve all currently working features and systems. Do not remove existing functionality or unnecessarily rewrite the project. Analyze the existing source code before modifying it.

## 2. Advanced Flight Physics

Improve the existing flight model with:

- Realistic lift, drag, thrust, and gravity.
- Aircraft mass and inertia.
- Realistic acceleration and deceleration.
- Angle of attack and aerodynamic stability.
- Stall detection and recovery.
- High-G maneuvers and G-force effects.
- Realistic banking and coordinated turns.
- Afterburner and engine performance simulation.
- Landing and takeoff physics.
- Ground friction and braking.
- Wind and atmospheric effects.

Flight behavior must respond dynamically to speed, altitude, throttle, aircraft configuration, and environmental conditions.

## 3. Advanced Aircraft Systems

Expand the aircraft systems with:

- Functional cockpit instrumentation.
- HUD flight information.
- Engine monitoring.
- Fuel consumption and remaining fuel.
- Landing gear indicators.
- Canopy animation.
- Warning and damage indicators.
- Aircraft damage and system failure simulation.
- Multiple camera perspectives.
- Cockpit and external flight views.

## 4. Tactical Combat System

Preserve and improve the existing weapon systems:

- AAM Shahab-6.
- AGM Thunder-6.
- Internal weapons bay.
- Target locking.
- Radar search and tracking.
- Missile camera.
- Weapon selection and ammunition management.

Add:

- More intelligent enemy aircraft.
- Moving ground targets.
- Defensive enemy behavior.
- Target identification.
- Mission-based combat objectives.
- Realistic projectile and missile trajectories.
- Improved explosions, smoke, and destruction effects.
- Combat scoring and mission statistics.

All weapons and combat systems must be integrated into the actual gameplay rather than being decorative interfaces.

## 5. Advanced Tactical Mission System

Expand the existing Operations Room and mission system.

Introduce mission categories such as:

- Air superiority.
- Interception.
- Strategic reconnaissance.
- Ground target engagement.
- Naval operations.
- Escort missions.
- Emergency response.
- Search and rescue.
- Carrier-based operations.
- Multi-stage tactical missions.

Each mission must include:

- Mission briefing.
- Defined objectives.
- Target locations.
- Mission completion conditions.
- Optional objectives.
- Scoring and rewards.
- Mission failure conditions.
- Return-to-base requirements.

Preserve the existing mission acceptance, cancellation, completion, and scoring systems.

## 6. Open World Environment

Expand the existing world with a larger and more detailed environment.

Preserve and improve:

- Cities and skyscrapers.
- Mountains.
- Snow-covered mountains.
- Forests.
- Airbases and runways.
- Aircraft carriers.
- Oil platforms.
- Hostile zones.
- Mission targets.

Add:

- Rivers and lakes.
- More realistic coastlines.
- Deserts and different terrain types.
- Roads and infrastructure.
- Dynamic weather.
- Fog and atmospheric effects.
- Day and night cycles.
- Sunrise and sunset transitions.
- Dynamic cloud systems.

The world should feel continuous and explorable, without unnecessary loading interruptions.

## 7. Aircraft Carrier Operations

Improve the existing aircraft carrier system.

Features:

- Takeoff from carrier decks.
- Landing on moving carriers.
- Carrier deck positioning.
- Landing approach guidance.
- Arresting and braking mechanics.
- Carrier navigation.
- Carrier-based mission scenarios.
- Visual carrier deck operations.

Carrier operations must be integrated with the flight physics and mission system.

## 8. World Map and Navigation

Improve the existing interactive world map.

Features:

- Zoom and navigation.
- Aircraft position tracking.
- Airbase locations.
- City markers.
- Aircraft carrier markers.
- Hostile territory markers.
- Mission target indicators.
- Destination selection.
- Distance calculations.
- Navigation information.

Keep the existing map categories and improve their clarity and usability.

## 9. Graphics and Visual Effects

Upgrade the visual quality while maintaining performance.

Implement:

- High-quality terrain materials.
- Improved aircraft materials.
- Realistic ocean shaders.
- Water reflections and waves.
- Dynamic lighting.
- Improved shadows.
- Volumetric-style clouds where performance allows.
- Engine exhaust and afterburner effects.
- Missile trails.
- Aircraft contrails.
- Smoke and fire.
- Explosions.
- Atmospheric haze.
- Cinematic camera effects.

Graphics quality must be scalable.

## 10. Sound and Audio

Expand the existing sound system with:

- Aircraft engine sounds.
- Afterburner audio.
- Cockpit warning sounds.
- Missile launch sounds.
- Missile flyby sounds.
- Explosions.
- Wind and atmospheric audio.
- Radio communication.
- Mission notifications.
- Carrier and runway environmental sounds.

Include individual volume controls and a complete sound on/off option.

## 11. Aircraft Destruction and Black Box

Improve the existing aircraft destruction system.

Include:

- Collision detection.
- Aircraft damage.
- Impact speed.
- Maximum recorded speed.
- Flight duration.
- Destroyed target count.
- Crash location.
- Flight statistics.
- Restart and recovery options.

Preserve the existing Black Box interface and its current recovery options.

## 12. Performance and Compatibility

- Optimize rendering and physics calculations.
- Support lower-performance integrated GPUs.
- Add Low, Medium, High, and Ultra graphics settings.
- Implement automatic quality adjustment when FPS drops.
- Optimize terrain and distant objects with LOD.
- Use efficient object management.
- Avoid unnecessary memory consumption.
- Preserve offline functionality where currently supported.
- Prevent black screens, broken models, and missing assets.
- Ensure stable performance during combat and large-world exploration.

## 13. Development Rules

1. Inspect the complete existing HTML, CSS, and JavaScript source before changing anything.
2. Identify existing systems and their dependencies.
3. Preserve all working features.
4. Avoid unnecessary rewrites.
5. Develop new systems in modular stages.
6. Test flight physics before expanding combat.
7. Test all mission types and weapon interactions.
8. Verify aircraft carrier takeoff and landing.
9. Check all keyboard controls and interface buttons.
10. Ensure that no feature is merely visual or non-functional.
11. Avoid introducing paid services or unnecessary external dependencies.
12. Deliver a working and playable version after each development phase.

## Final Vision

ALMAS V9 should become a complete sixth-generation fighter flight simulator featuring realistic flight behavior, advanced tactical combat, intelligent missions, a large open world, detailed cities and oceans, aircraft carrier operations, and cinematic visuals.

The priority is to create a genuinely playable flight simulator with interconnected systems, not simply a visually impressive demonstration.

---

# الماس — شبیه‌ساز پرواز نسل ششم
## نسخه V9 — توسعه پرواز تاکتیکی و جهان‌باز پیشرفته
### سند فنی توسعه و طراحی بازی

## ۱. هدف اصلی توسعه

بازی ALMAS V8 را به یک شبیه‌ساز پرواز جنگنده نسل ششم پیشرفته‌تر، واقع‌گرایانه‌تر و جذاب‌تر تبدیل کن.

نسخه جدید باید سیستم پرواز، مأموریت‌های تاکتیکی، نبرد هوایی، محیط جهان‌باز، عملیات ناو هواپیمابر و جلوه‌های بصری را گسترش دهد.

**الزام بسیار مهم:** تمام قابلیت‌ها و سیستم‌هایی که در نسخه فعلی درست کار می‌کنند باید حفظ شوند. هیچ قابلیت موجودی حذف نشود و پروژه بدون ضرورت از ابتدا بازنویسی نشود. قبل از تغییر، سورس فعلی را بررسی کن.

## ۲. سیستم فیزیک پرواز پیشرفته

مدل پرواز فعلی را با قابلیت‌های زیر بهبود بده:

- نیروی برآ، پسا، رانش و گرانش واقع‌گرایانه.
- جرم و اینرسی جنگنده.
- شتاب‌گیری و کاهش سرعت طبیعی.
- زاویه حمله و پایداری آیرودینامیکی.
- تشخیص و بازیابی وضعیت واماندگی.
- مانورهای با G بالا و تأثیر نیروی G.
- گردش و غلتش هماهنگ و واقع‌گرایانه.
- شبیه‌سازی پس‌سوز و عملکرد موتور.
- فیزیک تیک‌آف و فرود.
- اصطکاک زمین و ترمزگیری.
- تأثیر باد و شرایط جوی.

رفتار پرواز باید به‌صورت پویا به سرعت، ارتفاع، گاز موتور، وضعیت هواپیما و شرایط محیطی واکنش نشان دهد.

## ۳. سیستم‌های پیشرفته جنگنده

سیستم‌های هواپیما را گسترش بده:

- کابین خلبان با تجهیزات کاربردی.
- نمایشگر HUD اطلاعات پرواز.
- نمایش وضعیت موتور.
- مصرف سوخت و میزان سوخت باقی‌مانده.
- نمایش وضعیت ارابه فرود.
- انیمیشن باز و بسته‌شدن کابین.
- هشدارها و نشانگرهای آسیب.
- شبیه‌سازی آسیب هواپیما و خرابی سیستم‌ها.
- چندین زاویه دوربین.
- نمای کابین و نمای بیرونی پرواز.

## ۴. سیستم نبرد تاکتیکی پیشرفته

سیستم تسلیحات فعلی را حفظ و بهبود بده:

- موشک هوا‌به‌هوای شهاب-۶.
- موشک هوا‌به‌زمین تندر-۶.
- محفظه داخلی تسلیحات.
- قفل‌کردن اهداف.
- جست‌وجو و رهگیری راداری.
- دوربین موشک.
- انتخاب سلاح و مدیریت مهمات.

قابلیت‌های جدید:

- جنگنده‌های دشمن با هوش مصنوعی پیشرفته‌تر.
- اهداف زمینی متحرک.
- رفتار دفاعی برای دشمنان.
- شناسایی اهداف.
- اهداف رزمی وابسته به مأموریت.
- مسیر حرکت واقع‌گرایانه موشک‌ها و پرتابه‌ها.
- جلوه‌های بهتر انفجار، دود و تخریب.
- امتیازدهی و آمار نبرد.

تمام سلاح‌ها و سیستم‌های جنگی باید واقعاً در گیم‌پلی فعال باشند و صرفاً یک رابط نمایشی نباشند.

## ۵. سیستم مأموریت‌های تاکتیکی پیشرفته

اتاق عملیات و سیستم مأموریت فعلی را گسترش بده.

دسته‌بندی مأموریت‌های جدید:

- برتری هوایی.
- رهگیری جنگنده‌های دشمن.
- شناسایی استراتژیک.
- حمله به اهداف زمینی.
- عملیات دریایی.
- مأموریت اسکورت.
- واکنش اضطراری.
- جست‌وجو و نجات.
- عملیات مبتنی بر ناو هواپیمابر.
- مأموریت‌های تاکتیکی چندمرحله‌ای.

هر مأموریت باید شامل موارد زیر باشد:

- توضیحات و اطلاعات اولیه مأموریت.
- اهداف مشخص.
- موقعیت اهداف روی نقشه.
- شرایط تکمیل مأموریت.
- اهداف اختیاری.
- سیستم امتیاز و پاداش.
- شرایط شکست مأموریت.
- الزام بازگشت به پایگاه.

سیستم فعلی قبول مأموریت، لغو، تکمیل و امتیازدهی حفظ شود.

## ۶. محیط جهان‌باز

جهان فعلی را به محیطی بزرگ‌تر و جزئیات‌دارتر تبدیل کن.

موارد فعلی حفظ و بهبود داده شوند:

- شهرها و آسمان‌خراش‌ها.
- کوهستان‌ها.
- کوه‌های پوشیده از برف.
- جنگل‌ها.
- پایگاه‌های هوایی و باندهای پرواز.
- ناوهای هواپیمابر.
- سکوهای نفتی.
- مناطق متخاصم.
- اهداف مأموریت‌ها.

قابلیت‌های جدید:

- رودخانه و دریاچه.
- خطوط ساحلی واقع‌گرایانه‌تر.
- بیابان و انواع زمین.
- جاده‌ها و زیرساخت‌ها.
- آب‌وهوای پویا.
- مه و جلوه‌های جوی.
- چرخه شب و روز.
- تغییرات طلوع و غروب خورشید.
- سیستم ابرهای پویا.

جهان باید پیوسته و قابل اکتشاف باشد و تا حد امکان وقفه‌های غیرضروری بارگذاری نداشته باشد.

## ۷. عملیات ناو هواپیمابر

سیستم فعلی ناو هواپیمابر را توسعه بده.

قابلیت‌ها:

- برخاستن از عرشه ناو.
- فرود روی ناو در حال حرکت.
- موقعیت‌یابی روی عرشه.
- راهنمایی مسیر فرود.
- سیستم توقف و ترمزگیری مخصوص ناو.
- ناوبری ناو هواپیمابر.
- سناریوهای مأموریتی مبتنی بر ناو.
- نمایش بصری عملیات روی عرشه.

عملیات ناو باید با سیستم فیزیک پرواز و مأموریت‌ها هماهنگ باشد.

## ۸. نقشه جهان و ناوبری

نقشه تعاملی فعلی را بهبود بده.

قابلیت‌ها:

- زوم و جابه‌جایی روی نقشه.
- نمایش موقعیت جنگنده.
- نمایش موقعیت پایگاه‌های هوایی.
- نشانگر شهرها.
- نشانگر ناوهای هواپیمابر.
- نمایش مناطق متخاصم.
- نمایش اهداف مأموریت.
- انتخاب مقصد.
- محاسبه فاصله.
- اطلاعات ناوبری.

دسته‌بندی‌های فعلی نقشه حفظ شوند و خوانایی و کاربردپذیری آن‌ها افزایش پیدا کند.

## ۹. گرافیک و جلوه‌های بصری

کیفیت بصری را ارتقا بده، اما عملکرد بازی را حفظ کن.

موارد موردنیاز:

- متریال باکیفیت زمین.
- متریال واقع‌گرایانه‌تر جنگنده.
- شیدرهای پیشرفته اقیانوس.
- بازتاب آب و موج‌ها.
- نورپردازی پویا.
- سایه‌های بهبودیافته.
- ابرهای حجمی در صورت امکان و متناسب با عملکرد سیستم.
- جلوه خروجی موتور و پس‌سوز.
- رد موشک‌ها.
- رد بخار هواپیما.
- دود و آتش.
- انفجارها.
- مه جوی.
- جلوه‌های سینمایی دوربین.

کیفیت گرافیک باید قابل تنظیم باشد.

## ۱۰. سیستم صدا

سیستم صدای فعلی را توسعه بده:

- صدای موتور جنگنده.
- صدای پس‌سوز.
- صداهای هشدار کابین.
- صدای شلیک موشک.
- صدای عبور موشک.
- انفجارها.
- صدای باد و محیط.
- ارتباطات رادیویی.
- اعلان‌های مأموریت.
- صداهای محیطی ناو و باند پرواز.

برای صداهای مختلف کنترل حجم مستقل و امکان خاموش‌کردن کامل صدا در نظر بگیر.

## ۱۱. سیستم سقوط جنگنده و جعبه سیاه

سیستم فعلی نابودی جنگنده را بهبود بده.

موارد موردنیاز:

- تشخیص برخورد.
- محاسبه آسیب جنگنده.
- سرعت هنگام برخورد.
- بیشترین سرعت ثبت‌شده.
- مدت‌زمان پرواز.
- تعداد اهداف منهدم‌شده.
- موقعیت سقوط.
- آمار پرواز.
- گزینه‌های شروع مجدد و بازیابی.

رابط فعلی Black Box و گزینه‌های بازیابی آن حفظ شوند.

## ۱۲. بهینه‌سازی و سازگاری

- بهینه‌سازی رندر و محاسبات فیزیک.
- پشتیبانی از گرافیک‌های مجتمع و سیستم‌های ضعیف‌تر.
- اضافه‌کردن تنظیمات گرافیکی Low، Medium، High و Ultra.
- تنظیم خودکار کیفیت هنگام افت FPS.
- بهینه‌سازی زمین و اشیای دوردست با LOD.
- مدیریت بهینه اشیا.
- جلوگیری از مصرف غیرضروری حافظه.
- حفظ قابلیت اجرای آفلاین در بخش‌هایی که اکنون پشتیبانی می‌شوند.
- جلوگیری از صفحه سیاه، مدل‌های خراب و فایل‌های گمشده.
- حفظ عملکرد پایدار هنگام نبرد و اکتشاف جهان بزرگ.

## ۱۳. قوانین توسعه

۱. قبل از هر تغییری، سورس کامل HTML، CSS و JavaScript فعلی را بررسی کن.

۲. سیستم‌های فعلی و وابستگی‌های آن‌ها را شناسایی کن.

۳. تمام قابلیت‌هایی که درست کار می‌کنند حفظ شوند.

۴. از بازنویسی غیرضروری خودداری کن.

۵. سیستم‌های جدید را مرحله‌به‌مرحله و ماژولار توسعه بده.

۶. قبل از گسترش سیستم نبرد، فیزیک پرواز را آزمایش کن.

۷. تمام انواع مأموریت و تعاملات تسلیحاتی را آزمایش کن.

۸. تیک‌آف و فرود روی ناو هواپیمابر را بررسی کن.

۹. تمام کنترل‌های صفحه‌کلید و دکمه‌های رابط کاربری را آزمایش کن.

۱۰. هیچ قابلیتی صرفاً نمایشی یا غیرفعال باقی نماند.

۱۱. از سرویس‌های پولی و وابستگی‌های خارجی غیرضروری استفاده نکن.

۱۲. پس از هر مرحله توسعه، یک نسخه قابل اجرا و قابل بازی ارائه بده.

## چشم‌انداز نهایی

نسخه ALMAS V9 باید به یک شبیه‌ساز کامل پرواز جنگنده نسل ششم تبدیل شود که دارای رفتار واقع‌گرایانه پرواز، نبرد تاکتیکی پیشرفته، مأموریت‌های هوشمند، جهان‌باز گسترده، شهرها و اقیانوس‌های جزئیات‌دار، عملیات ناو هواپیمابر و جلوه‌های بصری سینمایی باشد.

اولویت این است که یک شبیه‌ساز پرواز واقعاً قابل بازی ساخته شود که تمام سیستم‌های آن با یکدیگر ارتباط داشته باشند، نه صرفاً یک نمایش گرافیکی زیبا.
