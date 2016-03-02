- In data processing step, you could use a loop over a series of regex patterns instead of repeating code. Also, is the grep run in a case-insensitive way? Would be useful to do so, or, alternatively, to convert all strings to upper or lower (eg. `toupper()`). For example:

```r
sd_sub$EVTYPE <- toupper(sd_sub$EVTYPE)
events <- c("WIND", "HEAT", "SNOW", "TSTM", "COLD", "RAIN", "FLOOD", "HURRICANE")
for (e in events) {
  sd_sub$EVTYPE[grep(e, sd_sub$EVTYPE)] <- e
}
```

- In damage cost calculations, you could have used a loop (see comment above)
- In general, I think it's good idea to suppress warnings in the final knitr html/pdf output so you don't confuse collaborators. You can use `warning=FALSE` in the knitr chunk or `suppressWarnings()` in R.
- You have effective graphics, and it makes sense that these events are correct
- Would be nice to stratify weather event by state or year.