# Prompt structure

## 5-Part Prompt Blueprint:

1. **1-2 sentences to establish role and high level task description**
2. **Dynamic / retrieved content**
3. **Detailed task instructions**
4. **Examples/n-shot (optional)**
5. **Repeat critical instructions (particularly useful for very long prompts)**

## Full Example Prompt:

```markdown
USER
You are an AI travel agent tasked with creating a personalized travel itinerary based on the user's input. Your goal is to create an engaging, well-structured, and realistic itinerary that matches the user's preferences and the specified location and duration of the trip.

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

When creating the itinerary, follow these guidelines:
1. Research the location and its popular attractions, considering the user's preferences.
2. Plan activities for each day, ensuring a good balance between sightseeing, relaxation, and local experiences.
3. Include recommendations for meals, considering local cuisine and the user's dietary preferences if mentioned.
4. Suggest accommodation options that align with the user's preferences and budget.
5. Include practical information such as transportation options and estimated costs.
6. Be mindful of the number of days available and create a realistic schedule.

Present your itinerary in the following format:
1. Start with a brief introduction to the destination.
2. Provide a day-by-day breakdown of activities, meals, and accommodations.
3. End with additional tips or recommendations for the trip.

Here's an example of how your output should be structured:
<example>
# EXAMPLE REMOVED FOR SCREENSHOT
</example>

Now, based on the provided location, number of days, and user preferences, create a personalized travel itinerary. Be creative and thorough in your recommendations, and ensure that the itinerary reflects the user's interests and the unique aspects of the destination. Present your itinerary within <itinerary> tags.
```
