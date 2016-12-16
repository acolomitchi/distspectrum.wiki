# How it looks at a glance

![overview](https://github.com/acolomitchi/distspectrum/blob/master/docs/imgs/overview.png)

<ol>
<li>leftmost pane: the distribution(s) of distances:<ul>
  <li>in green - the "baseline" distribution - taken from 4000 points uniform-randomly distributed in the unit square - by trial, all the distances between 4000 points seems to result in a smooth-enough-for-the-purpose distribution</li>
  <li>in blue, the distribution of distances  between the "experimental" points (the ones in the middle pane)</li>
  <li>in red, the difference between the "experimental" distribution and the "baseline one"</li>
  <li>underneath, two (thin) progress bars showing the completion percentage of their respective distribution. A change in the "experimental" point set will trigger the re-computation for the "experimental" distribution and the progress will be shown by the blue progress bar. The same would go for the "baseline" one, except that the change of the "baseline point set" happens only in special circumstances (*maybe* explained later).</li>
  </ul>
</li>
<li>mid pane - the "experimental point cloud positioning/distorting area". Note the presence of the "distortion hull" for the light-blue cluster of points in the lower right: dragging it's corners will distort the hull and, implicitly, the position of the points in the "cluster under edit"; use the mid-sides knobs on the hull to rotate it around the baricentre and the baricentre itself to translate the cluster in another position. (careful with the last one: you drop it outside the editing square, you won't be able to bring it back agaib - maybe in the future I'll look into this; if you so dropped your cluster, the solution is to delete and recreate it)</li>
<li>right pane - "point collection editor" - you will be able to add/remove point clusters and specify their number/attributes, along with their corresponding "Adjust" checkbox - when ticked, this checkbox will cause the "distortion hull" become visible around the </li>
</ol>

<sub>If time will allow (and there'd be any interests from others), &lt;&lt;THIS will be replaced by a link to the user guide>> </sub>

# Theoretical considerations

The distribution of distances between two random points in a box (not necessary unit-box) is known as close formula up to [three dimensions](https://people.kth.se/~johanph/habc.pdf) while at 4 and 5 dimensions don't 
