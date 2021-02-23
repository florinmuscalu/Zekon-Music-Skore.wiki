# FM_Score

## Appearcence

```java
public void setTrimLastLine(boolean trimLastLine)
```
```java
public boolean isTrimLastLine()
```

## Adding Elements
```java
public void ProgressReset()
```
```java
public void ProgressAdvance()
```
```java
public void ShowBoundingBoxes(@FM_BoundingBoxType int show)
```
```java
public int getShowBoundingBoxes()
```
```java
public boolean getCenterVertical()
```
```java
public void setCenterVertical(boolean center)
```
```java
public int getTimeSignature_n()
```
```java
public int getTimeSignature_d()
```
```java
public void setTimeSignature(@FM_TimeSignatureValue int numerator, @FM_TimeSignatureValue int denominator)
```
```java
public int getStaffCount()
```
```java
public int getVoiceCount()
```
```java
public void setVoiceCount(int voiceCount)
```
```java
public boolean isShowBrace()
```
```java
public void setShowBrace(boolean showBrace)
```
```java
public int getColor()
```
```java
public void setColor(int color)
```
```java
public boolean getStartBar()
```
```java
public void setStartBar(boolean b)
```
```java
public int getLines()
```
```java
public boolean getEndBar()
```
```java
public void setEndBar(boolean b)
```
```java
public float getPaddingS()
```
```java
public void setPaddingS(float percent)
```
```java
public float getPaddingVertical()
```
```java
public void setPaddingT(float count)
```
```java
public float getPaddingE()
```
```java
public void setPaddingE(float percent)
```
```java
public float getDistanceBetweenStaveLines()
```
```java
public void setDistanceBetweenStaveLines(float d)
```
```java
public float getDistanceBetweenRows()
```
```java
public void setDistanceBetweenRows(float d)
```
```java
public float getDistanceBetweenStaves()
```
```java
public void setDistanceBetweenStaves(float d)
```
```java
public int getFirstStaveClef()
```
```java
public void setFirstStaveClef(@FM_ClefValue int firstStaveClef)
```
```java
public int getSecondStaveClef()
```
```java
public void setSecondStaveClef(@FM_ClefValue int secondStaveClef)
```
```java
public Integer getKeySignature()
```
```java
public void setKeySignature(Integer keySignature)
```
```java
public void clearStaffNotes()
```
```java
public void addStaffNote(FM_BaseNote n)
```
```java
public void addStaffNote(FM_BaseNote n, int staff)
```
```java
public void addChord(List<FM_BaseNote> n, List<Integer> staff)
```
```java
public int getAlign()
```
```java
public void setAlign(@FM_Align int align)
```
```java
public void BeginTie()
```
```java
public void AddToTie(FM_Note n)
```
```java
public void EndTie()
```
```java
public void BeginTuple(String s)
```
```java
public void AddToTuple(FM_Note n)
```
```java
public void EndTuple()
```
```java
public void BeginBeam()
```
```java
public void AddToBeam(FM_Note n)
```
```java
public void EndBeam()
```
```java
public void setNoteSpacing(float noteSpacing)
```
```java
public boolean isMultiLine()
```
```java
public void setMultiLine(boolean multiLine)
```
```java
public boolean isAllowZoomPan()
```
```java
public boolean isAllowZoomControls()
```
```java
public void setAllowZoomControls(boolean allowZoomControls)
```
```java
public void setAllowZoomPan(boolean allowZoomPan)
```
```java
public int getStaveLineColor()
```
```java
public void setStaveLineColor(int staveLineColor)
```
```java
public int getNoteCount()
```
```java
public FM_BaseNote getNote(int index)
```
```java
public FM_BaseNote getLastNote()
```
```java
public int LoadFromJson(JSONObject obj)
```
```java
public void ShowScore(int measures)
```