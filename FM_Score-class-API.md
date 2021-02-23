## Adding FM_Score to your layout
```xml
<ro.florinm.FM_Score.FM_Score
    android:id="@+id/score"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toTopOf="parent" 
/>
```
## Setting its appearence
```java
public void setBackgroundColor(int color);
//  Set the score's background color.
//  If you don't set it yourself, the default is android.graphics.Color.argb(255, 224, 211, 175)
```
```java
public void setColor(int color)
//  Set the default color for the stave elements (notes, pauses, clefs, etc).
//  If you don't set it yourself, the default is android.graphics.Color.argb(255, 26, 28, 33)

public int getColor()
```
```java
public void setStaveLineColor(int staveLineColor)
//  Set the color for the stave lines.
//  If you don't set it yourself, the default is android.graphics.Color.argb(255, 50, 50, 50)

public int getStaveLineColor()
```
```java
public void setDistanceBetweenStaveLines(float d)
//  Set the distance between the stave's lines, in dp.
//  If needed, you have conversion functions between dp and px in FM_Const.
//  Default distance is 10. Minimum distance you can set is 5, and the maximum is 20.

public float getDistanceBetweenStaveLines()
//  Get the distance between the stave's lines in px.
```
```java
public void setDistanceBetweenStaves(float d)
//  Set the distance between staves when using two staves (for example one for the treble and one for the bass clef), measured in distances between stave lines.
//  Default distance is 5.

public float getDistanceBetweenStaves()
//  Get the distance between staves in px.
```
```java
public void setDistanceBetweenRows(float d)
//  A row consists of one or two staves, bounded together (for example, one for the Treble and one for Bass key).
//  When there are more notes that can fit on a single row, it will get split.
//  This function is setting the distance between rows measured in distances between stave lines.
//  Default distance is 10.

public float getDistanceBetweenRows()
//  Get the distance between rows in px.
```
```java
public void setPaddingS(float percent)
//  Set left padding (blank space between left margin and the start of the stave) in percent of the total width.
//  Default is 5%.

public float getPaddingS()
//  Get the left padding in px.
```
```java
public void setPaddingE(float percent)
//  Set right padding (blank space between right margin and the end of the stave) in percent of the total width.
//  Default is 5%.

public float getPaddingE()
//  Get the left padding in px.
```
```java
public void setPaddingVertical(float count)
//  This function is setting the distance between the top of the component and the start of the first stave measured in distances between stave lines.
//  Default is 5.

public float getPaddingVertical()
//  Get the distance between the top of the component and the start of the first stave in px.
```
```java
public void setTrimLastRow(boolean trimLastLine)
//  All rows are drawn completly across (from padding_left to width - padding_right).
//  Use this method to decide if the last row be drawn completly across, or only as long as it needs to be, in order to accomodate all the notes.
//  Default is false.

public boolean isTrimLastRow()
```
```java
public void setMultiRow(boolean multiRow)
//  If set, when needed it will split the staves in multiple rows. Otherwise, it will try to cram all the notes on a single row. This may result in issues if there are too many notes.
//  Default is false.

public boolean isMultiRow()
```
```java
public void setCenterVertical(boolean center)
//  When set, the initial view will be centered on the center of the resulting musical score. If you only have one row, or a number of rows that do not cover the entire height of the component, the score will be vertically centered.
//  Default is false.

public boolean getCenterVertical()
```
```java
public void setAlign(@FM_Align int align)
public int getAlign()

public void setShowBrace(boolean showBrace)
public boolean isShowBrace()

public void setStartBar(boolean b)
public boolean getStartBar()

public void setEndBar(boolean b)
public boolean getEndBar()

public void setNoteSpacing(float noteSpacing)

public void ShowScore(int measures)
```
## Helper functions
```java
public void ShowBoundingBoxes(@FM_BoundingBoxType int show)
public int getShowBoundingBoxes()
public int getNoteCount()
public FM_BaseNote getNote(int index)
public FM_BaseNote getLastNote()
```
## Controls
```java
public void setAllowZoomPan(boolean allowZoomPan)
public boolean isAllowZoomPan()
public void setAllowZoomControls(boolean allowZoomControls)
public boolean isAllowZoomControls()
```
## Progress bar methods
```java
public void ProgressReset()
public void ProgressAdvance()
```
## Score related methods
```java
public int getstaveCount()
public void setFirstStaveClef(@FM_ClefValue int firstStaveClef)
public int getFirstStaveClef()
public void setSecondStaveClef(@FM_ClefValue int secondStaveClef)
public int getSecondStaveClef()
public void setKeySignature(Integer keySignature)
public Integer getKeySignature()
public void setTimeSignature(@FM_TimeSignatureValue int numerator, @FM_TimeSignatureValue int denominator)
public int getTimeSignature_n()
public int getTimeSignature_d()
public void setVoiceCount(int voiceCount)
public int getVoiceCount()
public int getLines()
public void addstaveNote(FM_BaseNote n)
public void addstaveNote(FM_BaseNote n, int stave)
public void addChord(List<FM_BaseNote> n, List<Integer> stave)
public void clearstaveNotes()
public int LoadFromJson(JSONObject obj)
```
### Ties
```java
public void BeginTie()
public void AddToTie(FM_Note n)
public void EndTie()
```
### Tuplets
```java 
public void BeginTuplet(String s)
public void AddToTuplet(FM_Note n)
public void EndTuplet()
```
### Beams
```java
public void BeginBeam()
public void AddToBeam(FM_Note n)
public void EndBeam()
```