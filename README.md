# Gadget Flow plugin for Claude

Find gadgets and gifts for anyone on any budget. Filter by category, brand or use case, compare top picks side by side, share them, and read the latest from the Gadget Flow blog.

## Skills

- **find-gadgets**: Find gadgets, products or gift ideas on Gadget Flow, or read a Gadget Flow product page, review or blog guide.
- **filter-gadgets**: Narrow Gadget Flow products by budget, price range, category, brand, collection, use case, must-have features, availability, or current discount.
- **compare-gadgets**: Compare two to five Gadget Flow products side by side on price, availability, brand, site score and specifications.
- **share-gadgets**: Put Gadget Flow products, a comparison or a blog guide into a short list with Gadget Flow links that someone can copy and share with another person.

## MCP server

The plugin connects to the public Gadget Flow MCP server at https://thegadgetflow.com/mcp. The server needs no sign-in, and its tools are read-only.

## Data handling

The plugin runs no code of its own. Requests Claude makes through the Gadget Flow MCP server go to thegadgetflow.com, where usage is logged on the server (counters and an audit log in WP Admin). Privacy policy: https://thegadgetflow.com/privacy-policy/

## Links

- Website: https://thegadgetflow.com
- Privacy policy: https://thegadgetflow.com/privacy-policy/

## License

MIT License, see [LICENSE](LICENSE).
