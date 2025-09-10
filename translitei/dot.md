---
title: Challenges of a Multi-recension Edition Encoded in TEI
author: Alfred El Khoury, Christian Lück
---

# Challenges of a "Multi-recension Edition" { data-background-image="noise.gif" }

::: { .attribution .text-left }

Alfred El Khoury, University of Münster

Christian Lück, University of Münster

:::



# TEI-XML { data-background-image="noise.gif" }

## TEI-XML for Arabic Poetry  { .align-top .xxsmall .text-left }

::: { .text-left }

A verse from sad2, where `||` demarks the caesura between the two
hemistiches:

```txt
لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به || كمالًا على تفضيله ٱتّفقَ النصّ
```

Encoded in TEI-XML the order of the two hemistiches appears to be
reversed:

```xml
<l>لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به<caesura/>كمالًا على تفضيله ٱتّفقَ النصُّ</l>
```

:::

## The Order of Bytes  { .align-top .xxsmall .text-left }

::: { .xxsmall }

```txt
لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به || كمالًا على تفضيله ٱتّفقَ النصّ
```

```txt
00000000  d9 84 d9 90 d9 8a d9 87  d9 92 d9 86 d9 90 20 d8  |.............. .|
00000010  ad d9 90 d9 85 d9 89 20  d8 a7 d9 84 d8 b4 d9 87  |....... ........|
00000020  d8 a8 d8 a7 d8 a1 d9 90  20 d9 82 d8 a7 d8 b6 d9  |........ .......|
00000030  8d 20 d8 ad d9 88 d8 aa  d9 92 20 d8 a8 d9 87 20  |. ........ .... |
00000040  7c 7c 20 d9 83 d9 85 d8  a7 d9 84 d9 8b d8 a7 20  ||| ............ |
00000050  d8 b9 d9 84 d9 89 20 d8  aa d9 81 d8 b6 d9 8a d9  |...... .........|
00000060  84 d9 87 20 d9 b1 d8 aa  d9 91 d9 81 d9 82 d9 8e  |... ............|
00000070  20 d8 a7 d9 84 d9 86 d8  b5 d9 91 0a              | ...........|
0000007c
```
:::

. . .

::: { .xxsmall }

```xml
<l>لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به<caesura/>كمالًا على تفضيله ٱتّفقَ النصُّ</l>
```

```txt
00000000  3c 6c 3e d9 84 d9 90 d9  8a d9 87 d9 92 d9 86 d9  |<l>.............|
00000010  90 20 d8 ad d9 90 d9 85  d9 89 20 d8 a7 d9 84 d8  |. ........ .....|
00000020  b4 d9 87 d8 a8 d8 a7 d8  a1 d9 90 20 d9 82 d8 a7  |........... ....|
00000030  d8 b6 d9 8d 20 d8 ad d9  88 d8 aa d9 92 20 d8 a8  |.... ........ ..|
00000040  d9 87 3c 63 61 65 73 75  72 61 2f 3e d9 83 d9 85  |..<caesura/>....|
00000050  d8 a7 d9 84 d9 8b d8 a7  20 d8 b9 d9 84 d9 89 20  |........ ...... |
00000060  d8 aa d9 81 d8 b6 d9 8a  d9 84 d9 87 20 d9 b1 d8  |............ ...|
00000070  aa d9 91 d9 81 d9 82 d9  8e 20 d8 a7 d9 84 d9 86  |......... ......|
00000080  d8 b5 d9 91 d9 8f 3c 2f  6c 3e 0a                 |......</l>.|
0000008b
```
:::

## The Visual Order { .xxsmall .text-left }

- differs from the order of bytes
- is determined by the Bidi algorithm
- is **less** important than the order of bytes from an IT perspective
- is **more** important than the order of bytes from a readers and
  editors perspective
  
. . .

☇ clash between the requirements of the different stakeholders of a digital edition

. . .

What to do?

## What Not To Do! { .align-top .xxsmall .text-left }

**Never repair the visual order by rearranging the text!**

. . .

::: { .xxsmall }
:::: { .xxsmall }

~~`<l>كمالًا على تفضيله ٱتّفقَ النصُّ<caesura/>لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به</l>`~~

::::
:::

. . .

### Reasons

All tools for deriving printed books, websites etc. from TEI-XML rely
on its **byte order**.

. . .

Your TEI-XML documents are your main product which goes into long term
archiving. They make up the **research data** that you produce.

. . .

Research data is all about standard formats like TEI-XML which can be
processed with standard tools.

## What to do? { .align-top .xxsmall .text-left }

- understand the problem
- develop strategies
- use the right tools


## Understanding the problem { .align-top .xxsmall .text-left }

- the general problem of bi-directional text

> Der erste Halbvers lautet لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به und umfasst ...

![](bidi2.png)

<!--
<br/>

لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به, dichtet er.

<br/>
-->

- not only a problem of XML text encoding formats

- not simply cultural imperialism implemented in the digital paradigm

- a general problem of texts of two scripts running in different directions 

## Understanding the problem { .align-top .xxsmall .text-left }

- Arabic poetry encoded in TEI-XML is bi-directional text

```xml
<l>لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به<caesura/>كمالًا على تفضيله ٱتّفقَ النصُّ</l>
```

- Arabic text interleaved with Latin tag names

## Strategies { .align-top .xxsmall .text-left }

::: { .xxsmall }

1. use formats without tags like markdown
   - used by Kitab Project, propagated by OpenITI
   - not suitable for critical editions

:::

. . .

::: { .xxsmall }

2. hide the Latin tag names, make them invisible
   - oXygen XML editor in author mode
   - some web editors like LEAF writer
   - well suited for critical editions and for modelling every
     project-specific aspect you can think of
   - switch between views on the text with more or less information,
     e.g. show or hide variation

:::

. . .

::: { .xxsmall }

3. translate/transliterate the tag names to Arabic
   - proof of concept
   - has all the strengths of strategy 2
   - is accessible even through simple editors

:::


## oXygen { .align-top .xxsmall .text-left }

![](oxygen1.png)

available to the community: [https://github.com/scdh/ox4alea](https://github.com/scdh/ox4alea)


## oXygen { .align-top .xxsmall .text-left }

![](oxygen2.png)

available to the community: [https://github.com/scdh/ox4alea](https://github.com/scdh/ox4alea)


## oXygen { .align-top .xxsmall .text-left }

![](oxygen3.png)

available to the community: [https://github.com/scdh/ox4alea](https://github.com/scdh/ox4alea)


## Transliterate Tags { .align-top .xxsmall .text-left }

::: { .xxsmall }

```txt
لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به || كمالًا على تفضيله ٱتّفقَ النصّ
```
<!--
```txt
لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به || كمالًا على تفضيله ٱتّفقَ النصّ
```
-->
```xml
<l >لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به<caesura       />كمالًا على تفضيله ٱتّفقَ النصُّ</l >
```

```txt
00000000  3c 6c 20 3e d9 84 d9 90  d9 8a d9 87 d9 92 d9 86  |<l >............|
00000010  d9 90 20 d8 ad d9 90 d9  85 d9 89 20 d8 a7 d9 84  |.. ........ ....|
00000020  d8 b4 d9 87 d8 a8 d8 a7  d8 a1 d9 90 20 d9 82 d8  |............ ...|
00000030  a7 d8 b6 d9 8d 20 d8 ad  d9 88 d8 aa d9 92 20 d8  |..... ........ .|
00000040  a8 d9 87 3c 63 61 65 73  75 72 61 20 20 20 20 20  |...<caesura     |
00000050  20 20 2f 3e d9 83 d9 85  d8 a7 d9 84 d9 8b d8 a7  |  />............|
00000060  20 d8 b9 d9 84 d9 89 20  d8 aa d9 81 d8 b6 d9 8a  | ...... ........|
00000070  d9 84 d9 87 20 d9 b1 d8  aa d9 91 d9 81 d9 82 d9  |.... ...........|
00000080  8e 20 d8 a7 d9 84 d9 86  d8 b5 d9 91 d9 8f 3c 2f  |. ............</|
00000090  6c 20 3e 0a                                       |l >.|
00000094
```

```txt
<ل>لِيهْنِ حِمى الشهباءِ قاضٍ حوتْ به<كَِسُرَ/>كمالًا على تفضيله ٱتّفقَ النصُّ</ل>
```

```txt
00000000  3c d9 84 3e d9 84 d9 90  d9 8a d9 87 d9 92 d9 86  |<..>............|
00000010  d9 90 20 d8 ad d9 90 d9  85 d9 89 20 d8 a7 d9 84  |.. ........ ....|
00000020  d8 b4 d9 87 d8 a8 d8 a7  d8 a1 d9 90 20 d9 82 d8  |............ ...|
00000030  a7 d8 b6 d9 8d 20 d8 ad  d9 88 d8 aa d9 92 20 d8  |..... ........ .|
00000040  a8 d9 87 3c d9 83 d9 8e  d9 90 d8 b3 d9 8f d8 b1  |...<............|
00000050  d9 8e 2f 3e d9 83 d9 85  d8 a7 d9 84 d9 8b d8 a7  |../>............|
00000060  20 d8 b9 d9 84 d9 89 20  d8 aa d9 81 d8 b6 d9 8a  | ...... ........|
00000070  d9 84 d9 87 20 d9 b1 d8  aa d9 91 d9 81 d9 82 d9  |.... ...........|
00000080  8e 20 d8 a7 d9 84 d9 86  d8 b5 d9 91 d9 8f 3c 2f  |. ............</|
00000090  d9 84 3e                                          |..>|
00000093
```

:::

## Transliterate Tags { .align-top .xxsmall .text-left }

- TEI-XML supports alternative names for tags and attributes in schema
  specifications by `altIdent`

```xml
<elementSpec ident="caesura" mode="change">
  <altIdent xml:lang="en-Arab">كَِسُرَ</altIdent>
  <!--...-->
</elementSpec>
```

- Instead of translating the tag names we can transliterate them using
  ICU transliterations.

- There's an XPath binding to ICU transliterations, see
  [https://github.com/scdh/icu-xpath-bindings](https://github.com/scdh/icu-xpath-bindings).
