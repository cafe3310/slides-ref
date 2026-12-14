# >> how to organize information in your prompts

- Disorganized prompts are hard for Claude to comprehend
- **Use delimiters like XML tags to organize**
  - Just like section titles and headers help humans better follow information, **using XML tags `<></>` helps Claude understand the prompt's structure**
- Claude understands all types of delimiters; we just prefer XML because its boundaries are clear and it's token efficient

## Example Snippet:
```xml
You will be provided with the following information:

<location>
{{LOCATION}}
</location>

<num_days>
{{NUM_DAYS}}
</num_days>

<user_preferences>
{{USER_PREFERENCES}}
</user_preferences>

Present your itinerary within <itinerary> tags.
```

## Response Output:
```xml
<itinerary>
Adventure-Packed 3-Day Itinerary for Santorini, Greece
Welcome to Santorini...
Day 1: Exploring the Caldera
...
</itinerary>
```
