Public Economics, Market Failures, and Market Design Notebooks

This repo contains exploratory notebooks on public economics, market failures, information problems, and market design. The notebooks use small numerical examples to build intuition for how welfare, selection, competition, externalities, and asymmetric information interact in economic models. They are mostly simulation-based and are still a work in progress.


## `upward_sloping_demand`

This notebook explores when demand can slope upward and why that matters for welfare analysis. It distinguishes standard Giffen-good logic, where Marshallian demand can slope upward because of income effects, from information-driven cases like the market for lemons, where higher prices change beliefs about quality. The main point is that upward-sloping Marshallian demand can be consistent with standard welfare theory, while upward-sloping compensated demand or price-driven belief effects indicate a deeper market failure.

Relevant links:

- [Giffen good overview](https://en.wikipedia.org/wiki/Giffen_good)
- [Slutsky equation overview](https://en.wikipedia.org/wiki/Slutsky_equation)
- [Akerlof 1970, “The Market for Lemons”](https://www.jstor.org/stable/1879431)

---

## `entry_externalities`

This notebook uses a simple Cournot-style entry model to study how taxes and subsidies can affect the number of firms that enter a market. The code solves for symmetric firm output, profits, equilibrium entry, prices, and total market quantity under production and consumer tax/subsidy wedges. The goal is to build intuition for how subsidies can generate inefficient entry by changing private profitability without necessarily aligning entry with social surplus.

Relevant links:

- [Mankiw and Whinston 1986, “Free Entry and Social Inefficiency”](https://www.jstor.org/stable/2555547)
- [Cournot competition overview](https://en.wikipedia.org/wiki/Cournot_competition)
- [Entry deterrence / entry models overview](https://en.wikipedia.org/wiki/Barriers_to_entry)

---

## `rothchild_stiglitz`

This notebook illustrates adverse selection in insurance markets using ideas from Rothschild and Stiglitz. It focuses on how asymmetric information can lead to separating contracts, pooling failures, and possible nonexistence of competitive equilibrium. The broader goal is to connect information theory and market design to public economics questions about insurance regulation and welfare.

Relevant links:

- [Rothschild and Stiglitz 1976, “Equilibrium in Competitive Insurance Markets”](https://academic.oup.com/qje/article-abstract/90/4/629/1852951)
- [Wilson 1977, competitive exchange with adverse selection](https://www.sciencedirect.com/science/article/abs/pii/0022053177900047)


---

## `progressive_vs_flat_taxes`

This notebook simulates labor supply and labor market equilibrium under different tax systems. It compares no tax, a flat labor income tax, and a simple progressive tax schedule where the tax rate rises with the wage. The notebook solves household labor-leisure choices, intersects labor supply with labor demand, and computes welfare measures such as compensating variation and equivalent variation to understand how different tax systems affect labor, wages, consumption, and welfare.

Relevant links:

- [Labor supply overview](https://en.wikipedia.org/wiki/Labour_supply)
- [Compensating variation overview](https://en.wikipedia.org/wiki/Compensating_variation)
- [Equivalent variation overview](https://en.wikipedia.org/wiki/Equivalent_variation)
- [Mirrlees 1971, optimal income taxation](https://academic.oup.com/restud/article-abstract/38/2/175/1526504)
- [Saez, Slemrod, and Giertz 2012, taxable income elasticities](https://www.aeaweb.org/articles?id=10.1257/jel.50.1.3)


---

## `selection_vs_competiton`

This notebook compares selection and competition forces in a stylized insurance or health-plan setting. Individuals differ in expected costs and risk preferences, and the notebook compares outcomes under monopoly-style individualized choices versus competitive/common contract choices. The goal is to understand how plan generosity, enrollment, risk selection, and market structure interact in insurance markets.

Relevant links:

- [Einav, Finkelstein, and Cullen 2010, welfare in insurance markets](https://academic.oup.com/qje/article/125/3/877/1903663)

---

## Status

These notebooks are exploratory and primarily intended for learning and intuition-building. Some are polished examples, while others are rough simulations or notes that may change over time.