import OpenAI from "openai";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY, // <- Dein sicherer Key in Vercel
});

export default async function handler(req, res) {
  if (req.method !== "POST") {
    return res.status(405).json({ error: "Method not allowed" });
  }

  const { messages } = req.body;
  if (!messages) return res.status(400).json({ error: "Keine Nachrichten übermittelt" });

  try {
    const response = await openai.chat.completions.create({
      model: "gpt-4.1-mini",
      messages: messages,
    });

    res.status(200).json(response);
  } catch (error) {
    console.error(error);
    res.status(500).json({ error: "OpenAI Anfrage fehlgeschlagen" });
  }
}
