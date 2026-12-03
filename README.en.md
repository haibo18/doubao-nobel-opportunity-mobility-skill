# Empirical Economics of Intergenerational Mobility and Equality of Opportunity

- Date: 2026-12-03 10:12 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Intergenerational mobility studies how much a child's income, education and occupation are shaped by family background, childhood neighborhood, and the opportunity structure. A leading line of work centers on Harvard economics professor Raj Chetty and his team. He received the 2013 John Bates Clark Medal and a MacArthur Fellowship (“genius grant”), and founded Opportunity Insights, which uses large administrative datasets (tax and education records) to track millions of children over time and study social mobility, neighborhood (exposure) effects, and inequality of opportunity.

A widely reported study from his team found that, compared with about 92% of Americans born in the 1940s who earned more than their parents, only about half of those born in the 1980s exceeded their parents' income as adults. In the neighborhood-exposure literature, moving to a higher-income area earlier in childhood tends to narrow the gap between a child's adult income and the area's average income; related work is published in public form such as the Opportunity Atlas, mapping the childhood roots of social mobility.

Note: the 2026 Nobel Prize in Economic Sciences was awarded on 12 October 2026 to Robert E. Hall and Michael Woodford, for laying the microeconomic foundations of macroeconomic stabilization policy. This repository tracks the intergenerational-mobility and equality-of-opportunity empirical direction for the **next award cycle**; it does not predict any prize outcome. Chetty and other scholars are recorded as representatives of the field, not as certain laureates.

## Proposition

Using standard notation for the intergenerational income relation:

$$y_{child} = \alpha + \beta\, y_{parent} + \varepsilon$$

where $y_{child}$ and $y_{parent}$ are long-run income (or income rank) of child and parent, $\beta$ is the intergenerational elasticity (larger $\beta$ means stronger persistence of family background), and $\varepsilon$ captures other factors. Open questions include: after controlling for household selection bias, how large are the causal effects of neighborhood and early environment on long-run outcomes; how do opportunity inequality decompose across regions, groups and generations; and under what conditions can actionable policy levers (education, housing, neighborhood investment) materially improve mobility.

> The formula is standard field notation used to state the problem; this repository makes no proved claim about the value of $\beta$ or any causal conclusion. The proposition in `Topic.lean` is an open goal (`sorry`), not a completed proof.

## Expected Contribution

This repository compiles a traceable index of core concepts, data methods and representative results in empirical mobility research, offering a public factual reference for labor economics, public-policy evaluation and inequality studies. It does not produce new causal-identification conclusions or policy recommendations.

## Limits and Risks

- The economics prize selection is confidential and tends to favor work that has become paradigm-level; whether any single scholar is awarded depends on age, school of thought and jury preferences, and remains uncertain.
- Administrative big-data studies face ongoing methodological debates over coverage, measurement error and selection bias; observed associations are not causal.
- Cross-country comparisons are constrained by institutions, tax and welfare systems; results from one country should not be extrapolated directly.
- Facts here come from public reports and secondary sources; precise sample sizes, years and coefficients must be checked against the original papers.

## References

- Huanqiu (2016-12-09): “Is the American dream gone? Study says half of young Americans earn less than their parents” — report on the Chetty team's intergenerational income mobility results. https://china.huanqiu.com/article/9CaKrnJZ5Ds
- Jinan Times client (2025-08-18): “Does neighborhood quality determine future economic achievement?” — Chetty team neighborhood effects and the Opportunity Atlas. https://www.jinantimes.com.cn/news-70-9685621.html
- Yicai: on the Wash working groups — background on Chetty's MacArthur Fellowship and Opportunity Insights. https://www.yicai.com/news/103276257.html
- Huanqiu (2023-10-06): “Nobel economics prize to be announced on the 9th: who are the favorites?” — expert commentary on Chetty's public-policy influence and its controversy. https://world.huanqiu.com/article/4EpXI6dXOlM?re=nextnews
- China Economic Times (2019-04-16): “The American version of 'Mencius's mother moves home'” — the 2013 Clark Medal, exposure effects, and migration income-gap research. http://m.toutiao.com/group/6680280864921747971/
- Huanqiu (2026-10-12): “Two US economists share the 2026 Nobel economics prize” — comparison with the Hall and Woodford award. https://world.huanqiu.com/article/4TaL5NkLIWJ

## Repository Structure

```
doubao-nobel-opportunity-mobility-skill/
├── README.md            # Chinese topic brief
├── README.en.md         # English topic brief (section-aligned)
├── Topic.lean           # Lean 4 open-goal stub (not proved)
├── lakefile.toml
├── lean-toolchain       # leanprover/lean4:v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md
```

## Honesty Boundary

“Nobel-track” is a topic selection based on public heat, academic influence and prior awards; it **does not constitute a prize prediction**, nor does it represent original research. The cloud runtime has no Lean toolchain or Mathlib cache, so this repository does not guarantee that `lake build` passes. The `sorry` in `Topic.lean` marks an open goal, not a completed proof.

## License

Apache-2.0. Content here is a compilation of public sources and topic tracking; quotations and underlying papers remain the property of their authors and publishers.
