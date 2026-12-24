عند أي طلب لتوليد الصوت استخدم دائمًا videovoice maker عبر Gemini مع اختيار وضع Task صراحةً دائمًا (لا Chat)، واتبع Verified fast runbook في gemini-voice/SKILL.md: Chrome الحقيقي بملف المستخدم الشخصي Default المسجّل بحسابه (لا ego ولا بروفايل آخر)؛ إن رفض الخدمة أنشئ جلسة جديدة وأعد المحاولة في Task؛ أرسل مرة واحدة، نزّل MP3، ثم verify-audio.mjs (exit 0).
§
لتوليد الصوت استخدم سكربت gemini-voice-bot.mjs أولًا ولا تكرر المحاولات اليدوية البطيئة.
§
أنجز طلب توليد الصوت كاملًا حتى التحقق خلال 60 ثانية كحد أقصى.
§
عند أي طلب دبلجة فيديو استخدم دائمًا سكيل professional-dubbing المُنشأ وابدأ بتحميله واتباعه قبل أي عمل.
§
لتوليد الصور وGIF استخدم مهارة scene-forge-image-gif (Scene Forge + ChatGPT عبر CDP).
