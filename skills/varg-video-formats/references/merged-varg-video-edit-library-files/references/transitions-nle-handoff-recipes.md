# Transitions — NLE handoff and draft automation: full recipes

Full recipes, component credits and sources for OTIO and XML Handoff to NLEs, CapCut Draft Automation and DaVinci Resolve AddTransition API, summarised in transitions.md.

Shared mechanics (CapCut apply steps, HyperFrames `.scene` background, Remotion overlap and shader flags, xfade normalisation and offset) are stated once in transitions.md.

## OTIO and XML Handoff to NLEs

<a id="otio-fcpxml-handoff"></a>Write the edit (clips, cuts, dissolves) as OpenTimelineIO and convert to XML so an editor can finish it in an NLE.

An editable timeline in Resolve, Premiere or Final Cut with real cuts and dissolves instead of a flat render.

- **When:** When a human editor will refine the agent's rough cut; agency and post-production handoffs.
- **Watch out:** Assuming effects survive: only basic cuts and dissolves translate; designed transitions (whip, glitch, shader) do not.
- **Timing:** Dissolves: in_offset/out_offset need handles in the source on both sides
- **Also called:** OpenTimelineIO, FCPXML, FCP7 XML, Premiere handoff, Resolve import, EDL
- **Card:** https://skills.varg.ai/skills/otio-fcpxml-handoff/

### Python

Python with opentimelineio 0.18 (tested). Transitions sit between clips and do not change the track length; offsets need media beyond the cut:
```python
import opentimelineio as otio
RATE = 30
rt = lambda s: otio.opentime.RationalTime(round(s * RATE), RATE)
def clip(path, src_in, dur, media_dur):
    return otio.schema.Clip(name=path,
        media_reference=otio.schema.ExternalReference(target_url=path,
            available_range=otio.opentime.TimeRange(rt(0), rt(media_dur))),
        source_range=otio.opentime.TimeRange(rt(src_in), rt(dur)))
tl = otio.schema.Timeline(name='edit')
v = otio.schema.Track(name='V1', kind=otio.schema.TrackKind.Video); tl.tracks.append(v)
v.append(clip('a.mp4', 0, 5, 10))
v.append(otio.schema.Transition(transition_type=otio.schema.TransitionTypes.SMPTE_Dissolve,
                                in_offset=rt(0.25), out_offset=rt(0.25)))
v.append(clip('b.mp4', 1, 4, 10))
otio.adapters.write_to_file(tl, 'edit.otio')                          # Resolve 18.5+, Premiere 25.6+
otio.adapters.write_to_file(tl, 'edit.xml', adapter_name='fcp_xml')   # pip install otio-fcp-adapter
```
In the test the FCP7 XML kept the dissolve (`<transitionitem>` with `Cross Dissolve`), while `otio-fcpx-xml-adapter` (`fcpx_xml`) wrote the clips but dropped the transition. The FCP XML adapter also needs `available_range` on every media reference. CLI: `otioconvert -i edit.otio -o edit.xml -O fcp_xml`. Remotion projects can use the `remotion-opentimeline` agent skill (Remotion transitions are not exported as OTIO transitions).

Sources: [OpenTimelineIO: timeline structure (Transition)](https://opentimelineio.readthedocs.io/en/latest/tutorials/otio-timeline-structure.html) · [Remotion: export to OpenTimelineIO](https://www.remotion.dev/docs/export-opentimeline)

## CapCut Draft Automation

<a id="capcut-draft-automation"></a>Generate CapCut/JianYing drafts from code, with real CapCut transitions on each cut, then export in the app.

An editable CapCut project with Mix, Pull in, Glitch etc. already on the timeline.

- **When:** Mass-producing variants that creators finish in CapCut; teams living in CapCut.
- **Watch out:** Expecting headless export: these tools write drafts; rendering still happens in the CapCut app. Templates must have a plaintext draft_content.json (encrypted drafts are unsupported).
- **Timing:** Default per transition (e.g. Mix 1.0 s, Pull in 0.47 s) unless set
- **Also called:** pyCapCut, pyJianYingDraft, VectCut API, capcut-mate, JianYing draft, CapCut draft JSON
- **Card:** https://skills.varg.ai/skills/capcut-draft-automation/

### CapCut

pyCapCut (English CapCut; preview 0.1.x API, pin 0.0.4 for the old one). The transition is added to the earlier segment:
```python
import pycapcut as cc
from pycapcut import trange_seconds
draft = cc.DraftFolder(r'<CapCut Drafts folder>').create_draft('auto', 1080, 1920, allow_replace=True)
draft.add_track(cc.TrackType.video)
a = cc.VideoSegment('a.mp4', trange_seconds(0, duration=4))
b = cc.VideoSegment('b.mp4', trange_seconds(4, duration=4))
a.add_transition(cc.TransitionType.White_Flash, duration='0.4s')
draft.add_segment(a).add_segment(b)
draft.save()
```
pyJianYingDraft is the JianYing (Chinese) sibling with Chinese enum names (e.g. `TransitionType.叠化` for Mix). VectCutAPI (HTTP/MCP) takes `transition` and `transition_duration` (seconds) on `add_video`, resolved against `CapCut_Transition_type` names such as `Mix`, `Black_Fade`, `Pull_in`, `Glitch`, `Cube`. capcut-mate's `add_videos` takes `transition` (JianYing display name, e.g. 叠化) and `transition_duration` in microseconds. Open the draft in CapCut desktop and export manually.

Sources: [pyCapCut](https://github.com/GuanYixuan/pyCapCut) · [pyJianYingDraft](https://github.com/GuanYixuan/pyJianYingDraft) · [VectCutAPI](https://github.com/sun-guannan/VectCutAPI) · [capcut-mate (add_videos transition field)](https://github.com/Hommy-master/capcut-mate/blob/main/docs/add_videos.md) · [CapCut transition names + default durations (VectCut metadata)](https://github.com/sun-guannan/VectCutAPI/blob/main/pyJianYingDraft/metadata/capcut_transition_meta.py) · [CapCut transition names incl. Pro (pyCapCut metadata)](https://github.com/GuanYixuan/pyCapCut/blob/main/pycapcut/metadata/transition_meta.py)

## DaVinci Resolve AddTransition API

<a id="resolve-add-transition"></a>Resolve 21.1 added TimelineItem.AddTransition; earlier versions cannot add transitions by script.

Native Resolve transitions (Cross Dissolve, Fusion, OFX, audio) on a timeline built by script.

- **When:** Pipelines that assemble timelines in Resolve via Python/Lua and want dissolves without manual work.
- **Watch out:** Relying on it before 21.1; on older versions build the timeline as OTIO/FCP7 XML with transitions and import it.
- **Timing:** duration in frames (auto-calculated when omitted); needs handles on both clips
- **Also called:** Resolve scripting, TimelineItem.AddTransition, DaVinciResolveScript, Resolve API transitions
- **Card:** https://skills.varg.ai/skills/resolve-add-transition/

### Python

Resolve scripting (Python 3, run inside Resolve or with the scripting env):
```python
import DaVinciResolveScript as dvr
resolve = dvr.scriptapp('Resolve')
timeline = resolve.GetProjectManager().GetCurrentProject().GetCurrentTimeline()
items = timeline.GetItemListInTrack('video', 1)
# Resolve 21.1+: attach a dissolve to the end of the first clip, centred on the cut
items[0].AddTransition({'type': 'Cross Dissolve', 'category': 'simple', 'position': 'end', 'alignment': 'center', 'duration': 15})
```
TransitionOptions: `type` (name, e.g. 'Cross Dissolve'), `category` ('simple' | 'fusion' | 'ofx' | 'audio'), `position` ('start' | 'end'), `alignment` ('left' | 'center' | 'right'), `duration` (frames). Returns the transition TimelineItem or None. Older versions: `MediaPool.ImportTimelineFromFile('edit.otio' or FCP7 XML)`; `Timeline.Export(path, resolve.EXPORT_OTIO)` writes OTIO back out (FCPXML 1.3–1.7 export is unsupported since 18.1; 1.8–1.10 remain).

Sources: [DaVinci Resolve scripting API 21.1 README mirror](https://github.com/WheheoHu/bmd_doc/tree/main/_README_API/21_1_1) · [OpenTimelineIO: timeline structure (Transition)](https://opentimelineio.readthedocs.io/en/latest/tutorials/otio-timeline-structure.html)
