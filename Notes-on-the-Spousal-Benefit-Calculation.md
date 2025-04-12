These are just software author notes on how the calculation works, not intended for end user consumption. See https://ssa.tools/guides/spousal-benefit-filing-date instead.

See `spousalBenefitOnDateGivenStartDate()` in `src/lib/recipient.ts`.

There are also a bunch of rules around divorced / deceased spouses, which these notes do not cover.

For the purposes of "spousal benefit", we refer to the amount a person can receive as a benefit based on their spouse's earnings record. For the purpose of this document, we'll use "Alex" and "Chris" and we will discuss what Alex' benefit will be from Chris' earning's record.

1. The spousal benefit is the component of Alex' benefit _beyond_ what Alex would receive on their own personal benefit. In other words, if Alex's personal benefit was $200 and the total benefit is $250, then Alex' spousal benefit is $50. There is often some confusion in that the spousal benefit is considered the full $250 amount, but as we'll see, this is incorrect and the math becomes wrong.

2. If Alex's PIA is higher than half of Chris' PIA, the spousal benefit will be zero.

We first calculate the "base spousal benefit amount" `BASE`. `BASE` is half of Chris' PIA minus Alex' PIA. As above, if `BASE` is negative, the spousal benefit is zero. `BASE` does not depend on the filing dates of either Alex or Chris. It does depend on the current year as PIA is adjusted by COLA. However, since COLA is inflation neutral, we can just pretend going into the future that COLA is zero and `BASE` is a constant relative to filing date.

```
BASE = (1/2 Chris PIA) - (Alex PIA)
```

3. Alex cannot receive a spousal benefit before both Alex *and* Chris have filed. The spousal benefit starts at the later of the two filing dates. (There are different rules for divorcees, not mentioned here).

`BASE` is adjusted depending on when the spousal benefits started relative to Alex' normal retirement date.

For starting before normal retirement date, `BASE` is adjusted down:
 - 25 / 36 of one percent for each month in the first 3 years before NRA.
 - 5 / 12 of one percent for each month before that

If the start date is later than the normal retirement date, the spousal benefit is just `BASE`. In other words,  (ie: no increases).

This could cause the total benefits to be greater than half of Chris' PIA if the personal benefit has been adjusted to be higher due to starting benefits after NRA. There is an additional rule stating that the total benefits cannot be greater than 1/2 of the Chris' PIA, due to increasing the spousal benefit. This is compued by reducing the spousal benefit if the sum of the spousal and personal exceeds 1 / 2 of Chris' PIA.

