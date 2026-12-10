ScribbleCook

An AI-powered recipe management app built with React, Supabase and the Anthropic Claude API. It reads handwritten recipes from photos, answers cooking questions in context, and turns selected recipes into a consolidated shopping list.


✨ Features

📷 AI recipe extraction. Upload a photo of a handwritten recipe or a screenshot. Claude's vision capability returns the title, ingredients, instructions, cook time and servings as structured JSON, pre-filled into an editable form so the user can review before saving.

🧠 Self-improving prompts (few-shot learning). When a user corrects an AI extraction, the original and corrected versions are stored in PostgreSQL. The most recent corrections are injected into the next extraction prompt as examples, so accuracy improves with use, with no model fine-tuning.

🤖 Context-aware cooking assistant. A chat panel inside each recipe's detail view. The system prompt carries the recipe's title and ingredients, so questions about substitutions, timing and technique are answered in context. Conversation history is kept for the session.

🛒 AI shopping list generator. Select any number of recipes and Claude merges the ingredients, removes duplicates and groups them by category (Produce, Dairy, Meat, Pantry, Spices). Items can be ticked off while shopping.

📖 Recipe management. Three tabs (My Recipes, Family Recipes, Recipe Collection), manual add, photo upload, delete with confirmation, a detail view with step-by-step instructions, and real-time search.

🔐 Authentication. Email and password sign up, sign in and sign out via Supabase Auth, with session state shared app-wide through React Context.
