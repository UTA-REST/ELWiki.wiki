**Zane Miller in Dec17 / Jan18.**

The plot below shows the breaking yield of a sample of wires (California Fine Wire .008095 Stainless Steel 302, CFW2015936) stretched over N cm and affixed to a cathode wire fixture prototype. One end of the wire is set into a cathode-style fixture using steel set-screw, as per the default design. The wire then wraps around a pulley and back, returning through a second hole in the cathode prototype and then hanging vertically down, where it is tied to a bucket into which weights can be loaded.  The total weight at which the wire snapped is recorded.

[[images/WireBreakingHistogram.jpg|Wire breaking stresses|width=500px]]

As with the plot above, the plot below shows the breaking yield of the same sample of wires stretched over a small distance and affixed to the same cathode fixture prototype. The main differences between these tests are that the pulley has been eliminated from this system and the wire is stretched vertically instead of horizontally. The lack of a pulley in this test ensures that all tension is dependent on the wire itself and nothing is lost to friction with the pulley. Setting the experiment up vertically is the best way to simulate the conditions the actual experiment because it eliminates the need for a pulley or other device to secure the wire.

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/Vertical%20Wire%20Snap%20Results.jpg|Wire breaking stresses|width=750px]]

The plot below shows the total elastic strain of a set of wires. Colored circles show individual wires.  Black points with uncertainties show spread across the sample.  The first plot shows all data and averages, the second shows the averages only.  Stretched lengths were measured with 1mm resolution, and the total length of wire was 2.7m (1.35m each direction).  The cross sectional area of this wire is pi*(d/2)^2=3.14e-8 m^2.  Given that a load of 18lbs (80.062N) induces a stretch of 10 mm (0.01m), the we can estimate the Young modulus of this wire using the formula E = (F/A)/(deltaL/L), as E=693 GPa.  This wire is made of Stainless Steel 302, which according to various web sources has Young's modulus of 180-200 GPa.  We thus conclude this wire is not stretching as much as one would expect, and hence perhaps that the tension is not being fully transmitted across the corner piece of the fixture.

[[images/StretchVsTension_AllData.jpg|Wire breaking stresses|width=350px]][[images/StetchLengthVsTension.jpg|Wire breaking stresses|width=375px]]

As with the breaking tests, a vertical and horizontal setup was made to observe the stretch under both conditions. The plots below are the results of stretch tests done using both versions of the wire stretch tests. The average Young's Modulus was 247.49 GPa for the horizontal and 154.01 GPa for the vertical test. While both of these numbers are significantly better than earlier tests, they are still very different. The difference most likely comes from friction in the cathode fixture prototype, which will exist in the actual experiment when the wires are being tensioned.

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/Wire%20Stretch%20Test%20Comparison.jpg|Wire breaking stresses|width=650px]]

The plot above compares the elasticity of the same wire in both a horizontal and vertical orientation. The vertical test is closest to ideal conditions, while the horizontal test is closer to the conditions that will be used in the actual experiment. Though the elasticity of the wire under horizontal conditions is not ideal, it is still linear, meaning that overtensioning could be a viable solution to this problem.

EXPERIMENT:

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/Set%20Piece%20Front%20View.jpg|Cathode Set-piece Prototype|width=500px]]

For the horizontal tests, the wire begins on the left secured by a set screw, loops around a pulley, goes back through the cathode frame prototype and around another pulley attached to the bucket and is finally led back up and secured into the prototype with another set screw. For the tensile test to be usable, the wire needed to snap at either of the set screws used to hold the ends of the wire in place. This should be the weakest point in the wire, so a snap here would be effective in telling the maximum load of the wire. This test was not very good in terms of breaking yields or stretching for several reasons. The way the pulley attached to the bucket was set up, the load was split in two which made the stretch difficult to accurately measure without higher tension, and a higher tension couldn't be attained before the wire would snap. The pulley used to loop the wire back around to the cathode setpiece also provided unwanted friction which made both stretching and breaking results unreliable.

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/Far%20Pulley.jpg|Close-up of Pivot Pulley|width=500px]]

Since only one cathode frame prototype was available, for the horizontal test the wire needed to be looped back and attached to the bucket in order to perform the tension tests. The wire was wrapped around this pulley to prevent any kinks from forming in the wire and to minimize any friction that would hinder the effect of the bucket stretching the wire. Unfortunately when solving for the elasticity of the wire after the tension tests we found that the wire was not stretching as much as it should have been, leading us to believe that the pulley used to loop the wire back around to the same cathode frame prototype was providing more friction than expected. This was remedied with a vertical test instead of this horizontal setup as only the pulley acting as the load would need to be used.

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/Pulley%20Close%20Up.jpg|Close-up of Pulley|width=500px]]

The wire was looped under a second pulley, which was then connected with a much thicker wire to the handle of the bucket used to hold the weights used to perform the experiment. This allows us to attach the weighted bucket to the wire without creating any crimps or weak points in the wire, though it does divide the load between both sides of the wire. After passing under the pulley, the wire is led back up to the prototype cathode frame and secured with a set screw. The wire was originally looped several times around the handle of the bucket, but this formed a significantly weaker point than at the set screw due to crimping, leading to the wire snapping at much lower weights than with the pulley set up. Once the breaking tests were done, this looping was used to more accurately measure the stretching as it didn't split the load in two.

RESONANCE STUFF TO GO HERE:

Because of the discrepancy between the vertical and horizontal stretch tests, a method to accurately measure the tension between the cathode setpieces is needed. By sending an alternating current through the wire, which is over a magnet, and then sweeping the frequency to find where the wire visibly resonates, we can measure how much tension is between the cathode setpieces relative to what we are actually loading the bucket with. In this way we can still accurately tension the wire to the appropriate levels even though the setpiece provides non-trivial friction.

The formula used is f = 1/2L * sqrt(T/p) where f is the resonance frequency of the wire at that tension, L is the length of the wire, in this case 1.165m, T is the tension and p is the linear density, 0.000248688 for our wire.

The setup for the experiment is shown below:

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/5%20wires%20strung%20up.png|5 Wires Strung Up|width=500px]]

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/close%20up%20of%20plates.png|Close Up of Plates|width=500px]]

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/resonating%20wires.png|Resonating Wires|width=500px]]

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/5%20Runs%20Resonance%20Separate.jpg|Resonance Over 5 Runs|width=750px]][[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/5%20Runs%20Resonance%20Average%20with%20SD.jpg|Average Resonance with Error|width=825px]]

The above plots reaffirm that there is a predictable amount of tension being lost when the wire comes into contact with the cathode setpiece, though it still has a strictly linear relationship. Because of this we should still be able to reliably achieve specific tensions despite losing some to friction by over-tensioning the wire.


RESULTS:

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/3%20Spacings%20Max%20E%20Final%20Plot%20For%20Paper.jpg|Max Field Strength Vs. Wire Diameter Plot|width=500px]]

[[https://raw.githubusercontent.com/UTA-REST/ELWiki/master/Wire%20Conformity%20Plot.png|Field Conformity Plot|width=500px]]

PICTURE OF SIMULATION

This plot shows the distance from each wire where the electric field down the center of the entire region conformed to 90% of the nominal field for that region. Different combinations of wire spacings and diameter were simulated. The data indicates that wire diameter has little (if any) effect on how far the field takes to conform to its nominal value. From this data we can extrapolate that the less space in between wires, the less distance the field takes to reach nominal value, which is consistent when thinking that 0 spacing would be equivalent to a plate.
