# mecanum wheels

- iteration of omni-wheels
- all the wheels have parallel turning axis
  - the roller axis angle is 45degrees to the wheel 

```diff
+ manouverability
+ holonomic drive
+ cool
- not good grip with floor as normal wheels (not good for inclined floor)
- not good for road debris (when rollers stuck you are screwed)
- possibly worse maintenance (more bearings)
- robot can be pushed around (wheel rollers allow robot movement without motor input)
- harder to make (or more expensive to buy)
```

## roller types
### |-| = r-2t-1b roller type
= 2 tires 1 bearing in each roller
<p align="center">
<img src="http://www.wcproducts.net/media/catalog/product/cache/1/image/650x/040ec09b1e35df139433887a97daa66f/2/1/217-2586_6.jpg" height="200px" alt="|-| roller-2t-1b roller type" >
</p>

```diff
+ less bearings (cheaper)
+ wheels on sides - better for inclined floor
- bearing fix must be firm (or it can fall out)
- bearing stress not axial - thin bearings can get stuck
```


### -|- = r-1t-2b roller type
= 1 tire 2 bearings in each roller
<p align="center">
<img src="https://opentinkers.com/wp-content/uploads/2016/12/95067-2.png" height="200px" alt="-|- roller-1t-2b roller type" >
</p>

```diff
- no wheels on sides - worse for inclined floor (though mecanum are not good for inclined floor anyway)
+ bearing fix is firm cannot fall off
+ bearing stress is almost axial
```

### |-|-| = r-3t-2b roller type
= 3 tires 2 bearings in each roller
<p align="center">
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTLGaQXZblEF7Wrcjvd6dlG49IzhXB2pAlbCiVW9QgOU78Rrjmx" height="200px" alt="|-|-| roller-3t-2b roller type" >
</p>

```diff
+ wheels on sides - better for inclined floor
+ bearing fix is firm cannot fall off
+ bearing stress is almost axial
- most complicated build
```

# actual mecanum wheel models

it is a good idea to have it generated for different parameters

## mecanum with roller type r-2t-1b

- OpenSCAD generator [from thingiverse guy gchristopher](https://www.thingiverse.com/thing:1203230)
- [x] printed test it is good 
  - though r-2t-1b have it's problems
    - my bearings were not fixed enough and got loose

## mecanum with roller type r-3t-2b

- OpenSCAD generator [from thingiverse guy mfinn](https://www.thingiverse.com/thing:18784)
- [ ] will try