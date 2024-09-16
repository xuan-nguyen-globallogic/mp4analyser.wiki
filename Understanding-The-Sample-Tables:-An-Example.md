

This discussion applies to the case where the mp4 file is self-contained, and has an 'mdat' box containing the media data and a 'moov' box containing the metadata that references the media data. 

![iso_file](https://github.com/user-attachments/assets/422e51e5-014a-4cc4-9685-a69a8a40dec9)


(diagram from ISO/IEC 14496-12 – MPEG-4 Part 12)

Annex A. of ISO/IEC 14496-12 – MPEG-4 Part 12 contains a description of how the media data is laid out within the  file as an interleaved set of samples and how the sample table box container (stbl) contains a set of tables that are used to identify the position of individual samples within the file.

The text of the standard document is perfectly well written, but it greatly helps to understand the relationship between the different tables (stco, stsz, stsc etc.) through a worked example with real numerical data. Hence why I've written this page. 

First of all some definitions from the standard:
* **chunk:**
contiguous set of samples for one track
* **sample:**
all the data associated with a single timestamp

It is quite possible (and reasonably common) that a chunk only contains one sample, but it seems to be usual for a chunk to contain n-samples where n is a single or double-digit number.

The data for the example comes from a real file that has two tracks (track 1 is a audio track, track 2 is video track) and an mdat section located at 121915 bytes from the start of the file. The file I used was a actually a test file hevcds_1080p60_Main10_8M.mp4 from GPAC.

Each track has an stbl container and hence it's own set of sample tables.  

### stco: chunk offset box
Gives a byte offset for each chunk _from the start of the file_.

for **track 1** the start of the table looks like this:
```
Has header:
{"size": 1312, "type": "stco"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 324,
    "entry_list": [
        { "chunk_offset": 121923 } ,
        { "chunk_offset": 897412 } ,
        { "chunk_offset": 1170432 } ,
        { "chunk_offset": 1426814 } ,
```

and for **track 2** the start of the table looks like this:

```
Has header:
{"size": 1224, "type": "stco"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 302,
    "entry_list": [
        { "chunk_offset": 130635 },
        { "chunk_offset": 904603 },
        { "chunk_offset": 1177851 },
        { "chunk_offset": 1434346 },
```

So the first chunk of **track 1** (byte offset 121923) starts immediately after the 8 bytes of the mdat header and is followed by the first chunk of **track 2** which in turn is followed by the second chunk of **track 1** and so on. 

**Track 1** comprises 324 chunks and **track 2** 302 chunks so the chunks are not completely interleaved between tracks and some **track 1** chunks are adjacent to other **track 1** chunks 


### stsc: sample to chunk box
This table is used to work out how many samples a a given chunk contains. 


for **track 1** the table looks like this:

```
Has header:
{"size": 52, "type": "stsc"}


Has values:
{     "version": 0,
    "flags": "0x000000",
    "entry_count": 3,
    "entry_list": [
        { "first_chunk": 1,
            "samples_per_chunk": 12,
            "samples_description_index": 1 } ,
        { "first_chunk": 2,
            "samples_per_chunk": 11,
            "samples_description_index": 1 } ,
        { "first_chunk": 324,
            "samples_per_chunk": 5,
            "samples_description_index": 1 } 
    ]
}
```

and for **track 2** the start of the table looks like this:

```
Has header:
{"size": 1180, "type": "stsc"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 97,
    "entry_list": [
        { "first_chunk": 1,
            "samples_per_chunk": 31,
            "samples_description_index": 1 },
        { "first_chunk": 2,
            "samples_per_chunk": 30,
            "samples_description_index": 1 },
        { "first_chunk": 17,
            "samples_per_chunk": 29,
            "samples_description_index": 1 },
        { "first_chunk": 18,
            "samples_per_chunk": 28,
            "samples_description_index": 1 },
```

From this we ascertain that **track 1/chunk 1** contains 12 contiguous samples, **track 1/chunk 2** contains 11 samples and all other **track 1** chunks will contain 5 samples each. 

For **track 2**, **track 2/chunk 1** will contain 31 contiguous samples, **track 2/chunk 2** will contain 30 samples _(as will chunks 3 through to 16)_, **track 2/chunk 17** will contain 29 samples, **track 2/chunk 18** will contain 28 samples and so on.


### stsz: sample size box
This table states (in bytes) how large each individual sample within a given track is. 


for **track 1** the start of the table looks like this:

```
Has header:
{"size": 14256, "type": "stsz"}

Has values:
{
    "version": 0,
    "flags": "0x000000",            
    "sample_size": 0,
    "sample_count": 3559,
    "entry_list": [
        { "entry_size": 682 } ,
        { "entry_size": 683 } ,
        { "entry_size": 682 } ,
        { "entry_size": 683 } ,
        { "entry_size": 683 } ,
        { "entry_size": 682 } ,
        { "entry_size": 683 } ,
        { "entry_size": 886 } ,
        { "entry_size": 862 } ,
        { "entry_size": 786 } ,
        { "entry_size": 702 } ,
        { "entry_size": 698 } ,
        { "entry_size": 684 } ,
        { "entry_size": 713 } ,
        { "entry_size": 661 } ,
        { "entry_size": 638 } ,
        { "entry_size": 653 } ,
        { "entry_size": 640 } ,
        { "entry_size": 687 } ,
        { "entry_size": 633 } ,
        { "entry_size": 614 } ,
        { "entry_size": 619 } ,
        { "entry_size": 649 } ,
        { "entry_size": 663 } ,
        { "entry_size": 696 } ,
        { "entry_size": 675 } ,
        { "entry_size": 664 } ,
        { "entry_size": 654 } ,
        { "entry_size": 647 } ,
        { "entry_size": 651 } ,
        { "entry_size": 690 } ,
        { "entry_size": 739 } ,
        { "entry_size": 686 } ,
        { "entry_size": 654 } ,
        { "entry_size": 664 } ,
        { "entry_size": 677 } ,
        { "entry_size": 684 } ,
        { "entry_size": 686 } ,
        { "entry_size": 730 } ,
        { "entry_size": 665 } ,
        { "entry_size": 665 } ,
        { "entry_size": 655 } ,
        { "entry_size": 694 } ,
        { "entry_size": 697 } ,
        { "entry_size": 715 } ,
        { "entry_size": 669 } ,
        { "entry_size": 667 } ,
```

and for **track 2** the start of the table looks like this:

```
Has header:
{"size": 34160, "type": "stsz"}

Has values:
 {    "version": 0,
    "flags": "0x000000",
    "sample_size": 0,
    "sample_count": 8535,
    "entry_list": [
        { "entry_size": 532641 },
        { "entry_size": 53341 },
        { "entry_size": 14903 },
        { "entry_size": 6930 },
        { "entry_size": 1965 },
        { "entry_size": 384 },
        { "entry_size": 405 },
        { "entry_size": 2383 },
        { "entry_size": 433 },
        { "entry_size": 522 },
        { "entry_size": 9499 },
        { "entry_size": 2297 },
        { "entry_size": 415 },
        { "entry_size": 466 },
        { "entry_size": 3349 },
        { "entry_size": 506 },
        { "entry_size": 557 },
        { "entry_size": 86826 },
        { "entry_size": 18558 },
        { "entry_size": 8331 },
        { "entry_size": 2051 },
        { "entry_size": 420 },
        { "entry_size": 515 },
        { "entry_size": 2484 },
        { "entry_size": 403 },
        { "entry_size": 423 },
        { "entry_size": 9043 },
        { "entry_size": 2859 },
        { "entry_size": 368 },
        { "entry_size": 429 },
        { "entry_size": 3071 },
        { "entry_size": 360 },
        { "entry_size": 443 },
        { "entry_size": 83602 },
        { "entry_size": 17848 },
        { "entry_size": 8262 },
        { "entry_size": 1783 },
        { "entry_size": 405 },
        { "entry_size": 393 },
        { "entry_size": 2476 },
        { "entry_size": 435 },
        { "entry_size": 453 },
        { "entry_size": 8338 },
        { "entry_size": 2303 },
        { "entry_size": 423 },
        { "entry_size": 384 },
        { "entry_size": 2728 },
        { "entry_size": 403 },
        { "entry_size": 437 },
        { "entry_size": 88092 },
        { "entry_size": 18975 },
        { "entry_size": 9010 },
        { "entry_size": 2161 },
        { "entry_size": 368 },
        { "entry_size": 451 },
        { "entry_size": 2766 },
        { "entry_size": 480 },
        { "entry_size": 425 },
        { "entry_size": 8764 },
        { "entry_size": 2417 },
        { "entry_size": 444 },
        { "entry_size": 602 },
        { "entry_size": 2245 },
        { "entry_size": 512 },
        { "entry_size": 417 },
        { "entry_size": 78171 },
        { "entry_size": 17933 },
        { "entry_size": 7793 },
        { "entry_size": 1995 },
        { "entry_size": 371 },
        { "entry_size": 413 },
        { "entry_size": 2758 },
        { "entry_size": 431 },
        { "entry_size": 414 },
        { "entry_size": 8474 },
```

**Track 1** seems to be completely made up of small samples all of which are roughly the same size at around 600-700 bytes or so. **Track 2** on the other hand, has a much greater variability in the size in bytes of each sample. If you have any knowledge of MPEG video codecs (in this case it is actually HEVC) you can probably figure out why, namely I, B and P frames have different compression efficiency. You can probably guess the GOP structure as well.

From the **stco** and the **stsc** we know the first 12 samples of **track 1** will be found consecutively in **chunk 1** starting at byte position 121923 from the start of the file.

### stts: decoding time to sample box
With regard to random access into an AV presentation, an end consumer of the presentation is unlikely to express a desire to see the the 3000th sample of a presentation, much more likely the requirement would be to seek 100 seconds from the start. The stts maps samples to time.

for **track 1** the table looks like this:
```
Has header:
{"size": 24, "type": "stts"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 1,
    "entry_list": [
        {
            "sample_count": 3559,
            "sample_delta": 1024
        }
    ]
}
```

and for **track 2** the table looks like this:
```
Has header:
{"size": 24, "type": "stts"}

Has values:
{
    "version": 0,
    "flags": "0x000000",
    "entry_count": 1,
    "entry_list": [
        {
            "sample_count": 8535,
            "sample_delta": 1
        }
    ]
}
```
Both tables have exactly one entry. This means that all the samples for each track have the same duration. The standard does allow for multiple entries in the stts table, but I don't recall ever seeing more than one.

The standard states 'The Decoding Time to Sample Box contains decode time delta's: DT(n+1) = DT(n) + STTS(n) where STTS(n) is the (uncompressed) table entry for sample n.' i.e. the decode time of a given sample is the accumulated time deltas of all preceding samples in the track.

What units are the sample deltas measured in? We find this by looking at the **timescale** value defined in the media header box, **mdhd** of the track.

for **track 1** the **timescale** value is `24000` indicating units of 1/24000th of a second so the duration of all samples in **track 1** is 1024/24000th of a second.

for **track 2** the **timescale** value is `60` indicating units of 1/60th of a second so the duration of all samples in **track 2** is 1/60th of a second (considering **track 2** is a video track recorded at 60 fps this is not a surprising result.)  

### Putting it all together
From the above we can determine the byte and time offsets for the first few chunks and samples within the **mdat**. 

<table border="1">
<tr><th>track/chunk id (from tkhd and stco)</th><th>chunk offset(from stco)</th><th>samples per chunk (from stsc)</th><th>sample size (from stsz)</th><th>sample offset (combining data from stco, stsc and stsz) </th><th>sample time delta (from stts)</th><th>sample time from start in seconds (combining stts with timescale from mdhd)</th></tr>
<tr><td rowspan ="12">1/1</td><td rowspan ="12">121923</td><td rowspan ="12">12</td><td>682</td><td>121923</td><td>1024</td><td>0.00</td></tr>
<tr><td>683</td><td>122605</td><td>1024</td><td>0.04</td></tr>
<tr><td>682</td><td>123288</td><td>1024</td><td>0.09</td></tr>
<tr><td>683</td><td>123970</td><td>1024</td><td>0.13</td></tr>
<tr><td>683</td><td>124653</td><td>1024</td><td>0.17</td></tr>
<tr><td>682</td><td>125336</td><td>1024</td><td>0.21</td></tr>
<tr><td>683</td><td>126018</td><td>1024</td><td>0.26</td></tr>
<tr><td>886</td><td>126701</td><td>1024</td><td>0.30</td></tr>
<tr><td>862</td><td>127587</td><td>1024</td><td>0.34</td></tr>
<tr><td>786</td><td>128449</td><td>1024</td><td>0.38</td></tr>
<tr><td>702</td><td>129235</td><td>1024</td><td>0.43</td></tr>
<tr><td>698</td><td>129937</td><td>1024</td><td>0.47</td></tr>
<tr><td rowspan ="31">2/1</td><td rowspan ="31">130635</td><td rowspan ="31">31</td><td>532641</td><td>130635</td><td>1</td><td>0.00</td></tr>
<tr><td>53341</td><td>663276</td><td>1</td><td>0.02</td></tr>
<tr><td>14903</td><td>716617</td><td>1</td><td>0.03</td></tr>
<tr><td>6930</td><td>731520</td><td>1</td><td>0.05</td></tr>
<tr><td>1965</td><td>738450</td><td>1</td><td>0.07</td></tr>
<tr><td>384</td><td>740415</td><td>1</td><td>0.08</td></tr>
<tr><td>405</td><td>740799</td><td>1</td><td>0.10</td></tr>
<tr><td>2383</td><td>741204</td><td>1</td><td>0.12</td></tr>
<tr><td>433</td><td>743587</td><td>1</td><td>0.13</td></tr>
<tr><td>522</td><td>744020</td><td>1</td><td>0.15</td></tr>
<tr><td>9499</td><td>744542</td><td>1</td><td>0.17</td></tr>
<tr><td>2297</td><td>754041</td><td>1</td><td>0.18</td></tr>
<tr><td>415</td><td>756338</td><td>1</td><td>0.20</td></tr>
<tr><td>466</td><td>756753</td><td>1</td><td>0.22</td></tr>
<tr><td>3349</td><td>757219</td><td>1</td><td>0.23</td></tr>
<tr><td>506</td><td>760568</td><td>1</td><td>0.25</td></tr>
<tr><td>557</td><td>761074</td><td>1</td><td>0.27</td></tr>
<tr><td>86826</td><td>761631</td><td>1</td><td>0.28</td></tr>
<tr><td>18558</td><td>848457</td><td>1</td><td>0.30</td></tr>
<tr><td>8331</td><td>867015</td><td>1</td><td>0.32</td></tr>
<tr><td>2051</td><td>875346</td><td>1</td><td>0.33</td></tr>
<tr><td>420</td><td>877397</td><td>1</td><td>0.35</td></tr>
<tr><td>515</td><td>877817</td><td>1</td><td>0.37</td></tr>
<tr><td>2484</td><td>878332</td><td>1</td><td>0.38</td></tr>
<tr><td>403</td><td>880816</td><td>1</td><td>0.40</td></tr>
<tr><td>423</td><td>881219</td><td>1</td><td>0.42</td></tr>
<tr><td>9043</td><td>881642</td><td>1</td><td>0.43</td></tr>
<tr><td>2859</td><td>890685</td><td>1</td><td>0.45</td></tr>
<tr><td>368</td><td>893544</td><td>1</td><td>0.47</td></tr>
<tr><td>429</td><td>893912</td><td>1</td><td>0.48</td></tr>
<tr><td>3071</td><td>894341</td><td>1</td><td>0.50</td></tr>
<tr><td rowspan ="11">1/2</td><td rowspan ="11">897412</td><td rowspan ="11">11</td><td>684</td><td>897412</td><td>1024</td><td>0.51</td></tr>
<tr><td>713</td><td>898096</td><td>1024</td><td>0.55</td></tr>
<tr><td>661</td><td>898809</td><td>1024</td><td>0.60</td></tr>
<tr><td>638</td><td>899470</td><td>1024</td><td>0.64</td></tr>
<tr><td>653</td><td>900108</td><td>1024</td><td>0.68</td></tr>
<tr><td>640</td><td>900761</td><td>1024</td><td>0.73</td></tr>
<tr><td>687</td><td>901401</td><td>1024</td><td>0.77</td></tr>
<tr><td>633</td><td>902088</td><td>1024</td><td>0.81</td></tr>
<tr><td>614</td><td>902721</td><td>1024</td><td>0.85</td></tr>
<tr><td>619</td><td>903335</td><td>1024</td><td>0.90</td></tr>
<tr><td>649</td><td>903954</td><td>1024</td><td>0.94</td></tr>
<tr><td rowspan ="30">2/2</td><td rowspan ="30">904603</td><td rowspan ="30">30</td><td>360</td><td>904603</td><td>1</td><td>0.52</td></tr>
<tr><td>443</td><td>904963</td><td>1</td><td>0.53</td></tr>
<tr><td>83602</td><td>905406</td><td>1</td><td>0.55</td></tr>
<tr><td>17848</td><td>989008</td><td>1</td><td>0.57</td></tr>
<tr><td>8262</td><td>1006856</td><td>1</td><td>0.58</td></tr>
<tr><td>1783</td><td>1015118</td><td>1</td><td>0.60</td></tr>
<tr><td>405</td><td>1016901</td><td>1</td><td>0.62</td></tr>
<tr><td>393</td><td>1017306</td><td>1</td><td>0.63</td></tr>
<tr><td>2476</td><td>1017699</td><td>1</td><td>0.65</td></tr>
<tr><td>435</td><td>1020175</td><td>1</td><td>0.67</td></tr>
<tr><td>453</td><td>1020610</td><td>1</td><td>0.68</td></tr>
<tr><td>8338</td><td>1021063</td><td>1</td><td>0.70</td></tr>
<tr><td>2303</td><td>1029401</td><td>1</td><td>0.72</td></tr>
<tr><td>423</td><td>1031704</td><td>1</td><td>0.73</td></tr>
<tr><td>384</td><td>1032127</td><td>1</td><td>0.75</td></tr>
<tr><td>2728</td><td>1032511</td><td>1</td><td>0.77</td></tr>
<tr><td>403</td><td>1035239</td><td>1</td><td>0.78</td></tr>
<tr><td>437</td><td>1035642</td><td>1</td><td>0.80</td></tr>
<tr><td>88092</td><td>1036079</td><td>1</td><td>0.82</td></tr>
<tr><td>18975</td><td>1124171</td><td>1</td><td>0.83</td></tr>
<tr><td>9010</td><td>1143146</td><td>1</td><td>0.85</td></tr>
<tr><td>2161</td><td>1152156</td><td>1</td><td>0.87</td></tr>
<tr><td>368</td><td>1154317</td><td>1</td><td>0.88</td></tr>
<tr><td>451</td><td>1154685</td><td>1</td><td>0.90</td></tr>
<tr><td>2766</td><td>1155136</td><td>1</td><td>0.92</td></tr>
<tr><td>480</td><td>1157902</td><td>1</td><td>0.93</td></tr>
<tr><td>425</td><td>1158382</td><td>1</td><td>0.95</td></tr>
<tr><td>8764</td><td>1158807</td><td>1</td><td>0.97</td></tr>
<tr><td>2417</td><td>1167571</td><td>1</td><td>0.98</td></tr>
<tr><td>444</td><td>1169988</td><td>1</td><td>1.00</td></tr>
</table>




 