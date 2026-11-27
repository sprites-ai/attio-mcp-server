# Example prompts for the Attio MCP server

These work as written in Claude, ChatGPT, Cursor, Codex, Gemini CLI and the other clients listed in the README. Anything that changes the account comes back as an approval first.

## Read and report

- With Sprites, which LinkedIn and Google campaigns produced deals in Attio this quarter?
- Ask Sprites what is in our Attio deal pipeline by stage, with value.
- Use Sprites to count the people added to Attio last month and compare it with our Meta spend.
- Have Sprites list the Attio companies with open deals and check whether we are advertising to them on LinkedIn.

## Recurring

- Every Monday, have Sprites compare Attio deals won with last week’s ad spend.

## Tips

- Name the campaign, ad set or page in full. Sprites receives only the request, not the earlier chat.
- Say the period ("last 30 days", "this quarter"); your client passes today's date so it resolves correctly.
- Working on several businesses? Say "switch to <business name>" first (`choose_business`).
- To compare channels, ask about them in one request, for example "compare Google and Meta CPA last month".
