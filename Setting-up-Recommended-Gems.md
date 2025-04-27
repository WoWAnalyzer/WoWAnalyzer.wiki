In the Preparation section there are indicators of:
* Gear Enchants
* Temporary weapon enhancements 
* Gear Gemming
* Flask usage
* Potion usage
* Food usage

While each item supported in that section has their own way of working this document will focus on the setting up of Recommended Gems.

# What are Recommended Gems?
Gems that the Analysis Writer deems to be the optimal gems to be used for the spec.

# Does this feature support Classic?
At the current time the Gem section is only supported for retail.

# Why would you want to mark them?
A piece of gear fully gemmed with a recommended gem of the highest quality will be given the performance rank of perfect.

#What happens if there is no recommended gems set?
Perfect (blue) becomes unattainable.  Good will be the highest available. (Fully gemmed with highest quality gem.)

# How do you setup Recommended gems?
Under src/analysis/retail/{class}/{spec}/Guide.tsx if you are providing the PrepartionSection you will have:
`<PreparationSection />`
This section can take several properties.  For this document will focus on the `recommendedGems` property.
## What is `recommendGems` and what does the variable take?
`recommendGems` is an array of Item Ids for Gems.  A list of gems can found at `common/ITEMS/<expansion>/gems`
While you can put the item id straight into an array of `number[]` I would recommend using the gems constant for readability.  This is the import statement from when this document was written.

`import gems from 'common/ITEMS/thewarwithin/gems';`

This will allow you to setup a variable:
`const RECOMMENDED_GEMS: number[] = [
  gems.ELUSIVE_BLASPHEMITE_R3.id,
  gems.DEADLY_EMERALD_R3.id,
];`

Notice using the `gems` constant allows for this statement to be easily read as the Elusive Blasphemite and Deadly Emerald are the recommended gems.  Now that we have the variable setup we need to pass that to the Preparation Section.
`<PreparationSection
    recommendedGems={RECOMMENDED_GEMS}
  />`

## Now that 'recommendedGems' is setup what does that look like in the UI?
![image](https://github.com/user-attachments/assets/f19a709f-6432-4323-91a0-ddcfd5d0345f)

Since we setup Elusive Blasphemite and Deadly Emerald, you'll notice that this particular player has 2 perfect marked gear as the gem sockets are fully set with recommend gems on the Neck and Finger 1 slots.  The Finger 2 on the other hand is green as while the slot does not have the recommend gems all slots are filled with max quality gems.

Congratulations you can now setup 'recommendedGems'.  The other recommended variables do work similar but, I would recommend looking at their implementation to see what they specifically take.