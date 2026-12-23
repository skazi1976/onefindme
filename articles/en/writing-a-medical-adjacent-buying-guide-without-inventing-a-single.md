# Writing a medical-adjacent buying guide without inventing a single fact

*Originally published at [dev.to](https://dev.to/ohadfarkash/writing-a-medical-adjacent-buying-guide-without-inventing-a-single-fact-llj) · OneFindMe article archive · [onefindme.com](https://onefindme.com/)*

We run [OneFindMe](https://onefindme.com/?utm_source=devto&utm_medium=article), a product search that also publishes buying guides. This week we added five guides around hair transplants, which is a problem for a shopping site: you cannot buy a transplant on a marketplace, and anything that sounds like medical advice and is wrong does real harm.

Here is the set of rules we wrote the five guides under. None of it is clever; it is the discipline that matters.

## 1. Every number carries its source in the same sentence

Not in a footnote, in the sentence: "the full result shows at 10 to 18 months (NHS)", "FUE was 85.4% of men's procedures in 2024 (ISHRS census)". A reader, a reviewer or an AI assistant quoting the page can check each claim without hunting. Each guide ends with the source list and the date we read it.

## 2. When sources disagree, show the disagreement instead of averaging it

Aftercare is the clearest case. The ISHRS itself says washing and exercise instructions "truly differ by the surgeon". So the [recovery checklist](https://onefindme.com/hair/guide/hair-transplant-recovery-checklist?utm_source=devto&utm_medium=article) puts four published instructions (three US clinics and the NHS) side by side in one table: the first wash ranges from day 1 to about day 6, and tells the reader to follow their own surgeon's sheet. An averaged "wash on day 3" would be a fact nobody published.

## 3. Products only where the reader actually buys something

The pages do not sell a transplant. They list what people buy around the decision: a neck pillow for sleeping upright, a loose cap, hair fibres while the grafts grow, a hair system for those who decide against surgery, toppers for women. The product rows come from a live search with filters (rating, orders, words that must and must not be in the title), so prices are today's, not typed by hand. One filter we had to add after the first render: cartoon plush pillows were matching "U-shaped neck pillow".

## 4. Say what a thing cannot do

"Hair fibres do not treat hair loss (ISHRS)." "A transplant is usually not suitable for alopecia areata (NHS)." "Travel insurance normally does not cover complications (NHS)." These sentences cost nothing and are the ones that make the rest believable.

## 5. Make it readable by agents too

The guides are listed in our `llms.txt` and searchable through our MCP server's `search_guides` tool, so an assistant asked "what should I check before a hair transplant in Turkey" can get the [page with its sources](https://onefindme.com/hair/guide/hair-transplant-abroad-risks?utm_source=devto&utm_medium=article) instead of a forum guess.

The five guides: [transplant or hair system](https://onefindme.com/hair/guide/hair-transplant-vs-hair-system?utm_source=devto&utm_medium=article), [recovery checklist](https://onefindme.com/hair/guide/hair-transplant-recovery-checklist?utm_source=devto&utm_medium=article), [hair fibres and concealers](https://onefindme.com/hair/guide/hair-fibers-and-concealers?utm_source=devto&utm_medium=article), [transplant for women](https://onefindme.com/hair/guide/hair-transplant-for-women?utm_source=devto&utm_medium=article) and [transplant abroad](https://onefindme.com/hair/guide/hair-transplant-abroad-risks?utm_source=devto&utm_medium=article).
