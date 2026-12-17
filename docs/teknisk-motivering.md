# Teknisk motivering: Prestanda

## Beslut

Lighthouse should block a pull request if JavaScript files are too large, too much data is transferred, or CLS is too high. LCP only gives a warning because loading times can vary between CI runs.

## Vad den stoppar och vad den släpper igenom

The job tests the homepage, one guide and the guide list, with three Lighthouse runs per page. It checks JavaScript size, total transferred data, CLS and LCP.

It does not test every page or show exactly how the website works for every user.

[This failed run](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/actions/runs/46302093341) failed because JavaScript exceeded the old 100,000-byte limit. The other CI jobs passed, so it was a performance budget failure.

The current limits are 58,000 bytes for JavaScript, 70,000 bytes total and 0.1 for CLS. These can fail the job. LCP has a 2,500 ms warning limit.

## Alternativet vi valde bort

We could use warnings for all performance problems. But then, large files and layout problems could go unnoticed. That is why we block some problems but only warn about LCP.

## Priset

The Performance job took 3 minutes and 33 seconds in the linked run. It also takes time to check reports and maintain the limits.

## Vad som hade fått mig att byta

If 3 out of 10 blocked pull requests in one quarter turned out to be false alarms, I would reconsider the limits.

## Dokumentationen jag läste

- Page: [Lighthouse CI documentation](https://googlechrome.github.io/lighthouse-ci/docs/configuration.html)
- Read: 16 December 2026
- What I learned: `error` fails the job, while `warn` only shows a warning.
- What it did not answer: How much LCP changes between our CI runs.

## Underskrift

Maria Magdalena Rios, 16 December 2026

I have written this in my own words and can defend my decisions orally.