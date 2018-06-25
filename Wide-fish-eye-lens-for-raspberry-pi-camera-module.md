`rpcm = raspberry pi camera module`

# Type
`1/4" M12 Mount 1.05mm Focal Length Fisheye Camera lens LS-40180`
- bought cheaply on ebay
   - adapter was there too (though different hole diameter)
- selected cause someone on the internet used it.
- i failed to center the adapter
![Original view through the lens](static/lens_original.jpg)

# How

- firstly i thought it can be used with the original rpcm lens mount
   - so i just added the whole lense wiht a mount around the original rpcm lens mount
   - and unscrewed the original lens from the mount
      - in the process i have destroyed the original lens (scratch)
      - if you try to remove the rpcm lens please print the tools
         - possible [tools for raspberry pi camera module lens removal](https://www.thingiverse.com/thing:1574661)
   - though it `did not work` as the fish eye lense needed to be closer to the cmos chip
- finally i removed the original rpcm lens mount from the cmos chip pcb
   - using this [video in which the guy removes it to get rid of ir filter](https://www.youtube.com/watch?v=HtjkNyEt4xU)
   - used this tool
      - [nozzle cleaner 2mm](https://i.ebayimg.com/images/g/Ou8AAOSw-olaTQv7/s-l300.jpg) - from ebay
   - and scratched carefully though thoroughly around all edges of the chip, but the one where is the flex cable
      - in clean not-dusty environment
         - when it was not powered, duh!
      - for like 15 minutes
      - until i got inside from all 3 sides
      - gently used sharp knife on the flex cable side
      - used my fingernails from the left side of the pcb where there are no conductors (as described in the video)
      - to get under the adapter body and gently flipped if off
      - leaving just the cmos chip pcb (scary)
         - do not touch it

   - then there was some dust
      - removed gently using q-tips

- the fisheye lens adapter fixing
   - made a little rectangular hole for the flex-cable on the side using little file
   - made new holes for it into the original rpcm pcb
      - just next to the original ones

