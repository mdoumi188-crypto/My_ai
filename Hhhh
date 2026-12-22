export default async function handler(req, res) {
    if (req.method !== 'POST') return res.status(405).json({ error: 'Method Not Allowed' });

    const { prompt, history = [], image, mimeType, isImageGen } = req.body;
    const API_KEY = process.env.GEMINI_API_KEY;

    if (!API_KEY) return res.status(500).json({ error: 'مفتاح GEMINI_API_KEY ناقص في Vercel' });

    try {
        if (isImageGen) {
            const clean = prompt.replace(/^(ارسم|تخيل|صمم|صورة|imagine|draw)[:\s]*/i, '').trim() || prompt;
            const url = `https://pollinations.ai{encodeURIComponent(clean)}?width=1024&height=1024&nologo=true`;
            return res.status(200).json({ generatedImage: url });
        }

        const contents = [...history.slice(-10)];
        const parts = [];

        if (image && mimeType) {
            parts.push({ inlineData: { data: image, mimeType: mimeType } });
        }
        parts.push({ text: prompt || "اشرح هذه الصورة بالتفصيل." });
        contents.push({ role: "user", parts: parts });

        const response = await fetch(`https://googleapis.com{API_KEY}`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                systemInstruction: {
                    parts: [{ text: "أنت مساعد ذكي سريع يشبه Meta AI. أجب بنفس لغة أو لهجة المستخدم واستعمل بحث جوجل للمعلومات الحديثة." }]
                },
                contents: contents,
                tools: [{ googleSearch: {} }]
            })
        });

        const data = await response.json();
        if (data.error) return res.status(500).json({ error: data.error.message });

        const reply = data.candidates?.[0]?.content?.parts?.[0]?.text || "ما لقيتش جواب دابا.";
        return res.status(200).json({ reply });
    } catch (error) {
        return res.status(500).json({ error: 'خطأ في السيرفر' });
    }
}
