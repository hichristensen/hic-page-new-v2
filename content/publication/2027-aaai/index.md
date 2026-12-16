---
# Documentation: https://docs.hugoblox.com/managing-content/

title: "Reward Structure Shapes the Interaction Between Episodic Exploration and Neural Memory in Reinforcement Learning"
authors: [Jai Malegaonkar, Rohan Patil, Henrik I. Christensen]
date: 2026-12-16T13:55:57-08:00
doi: "https://arxiv.org/abs/2608.05111"

# Schedule page publish date (NOT publication's date).
publishDate: 2026-12-16T13:55:57-08:00

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: "American Association for Artificial Intelligence"
publication_short: "AAAI-2027"

abstract: "In partially observable reinforcement learning, agents must explore to encounter useful information and remember it to guide later decisions. Exploration bonuses and memory architectures are often evaluated independently, leaving their interaction underexplored. We evaluate two observation-based episodic bonuses across five memory environments using on-policy recurrent PPO. We observe three interaction patterns. Under sparse rewards, bonuses amplify performance differences on MysteryPath, where agents discover an invisible path and must remember it across falls, and equalize performance on MemoryS13, where agents seek out a single cue and use it at a distant junction. On TinyReproduce, where the sequence to recall arrives on a fixed schedule, bonus effects are near-null. On MysteryPath, both bonuses improve success across all five architectures when familiar locations earn rewards or falls incur penalties. When rewards instead track path progress, even the direction of the effect depends on the architecture and bonus. We use observation-anchored reward machines to distinguish structural sparsity, which concerns the history needed to reproduce returns, from potential sparsity, which concerns whether shaping can improve greedy action selection. Together, these findings highlight how the value of exploration depends on what agents can discover and what they must remember.
"

# Summary. An optional shortened abstract.
summary: ""

tags: []
categories: []
featured: false

# Custom links (optional).
#   Uncomment and edit lines below to show custom links.
# links:
# - name: Follow
#   url: https://twitter.com
#   icon_pack: fab
#   icon: twitter

url_pdf: 
url_code:
url_dataset:
url_poster:
url_project:
url_slides:
url_source:
url_video:

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: [cogrob]

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---
