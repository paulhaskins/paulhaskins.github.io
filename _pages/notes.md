---
layout: page
title: Notes
permalink: /notes/
description: Personal working notes and coursework PDFs.
nav: true
nav_order: 1
sitemap: false
---

<style>
  #notes-gate input[type="password"] {
    background: transparent;
    border: 1px solid var(--global-divider-color);
    color: var(--global-text-color);
    padding: 0.5em 0.75em;
    border-radius: 4px;
    font-size: 1em;
    margin-right: 0.5em;
  }
  #notes-error {
    color: #c0392b;
    margin-top: 0.5em;
  }
  .notes-group h2 {
    margin-top: 1.5em;
    margin-bottom: 0.25em;
    font-size: 1.1em;
    color: var(--global-theme-color);
  }
  .notes-list {
    list-style: none;
    padding-left: 0;
    columns: 2;
  }
  .notes-list li {
    padding: 0.15em 0;
  }
  .notes-list a {
    color: var(--global-text-color);
    text-decoration: none;
    border-bottom: 1px dotted var(--global-divider-color);
  }
  .notes-list a:hover {
    color: var(--global-theme-color);
  }
  @media (max-width: 600px) {
    .notes-list {
      columns: 1;
    }
  }
</style>

<div class="notes-group">
  <h2>Public</h2>
  <div class="row row-cols-1 row-cols-md-3">
    <div class="col">
      <a href="{{ '/assets/pdf/notes/qfsg/m/t.pdf' | relative_url }}" target="_blank" rel="noopener">
        <div class="card h-100 hoverable">
          <img class="card-img-top" src="{{ '/assets/img/qfsg_m_preview.jpg' | relative_url }}" alt="qfsg/m thumbnail">
          <div class="card-body">
            <h2 class="card-title">qfsg/m</h2>
          </div>
        </div>
      </a>
    </div>
    <div class="col">
      <a href="{{ '/assets/pdf/notes/qfsg/cft/t.pdf' | relative_url }}" target="_blank" rel="noopener">
        <div class="card h-100 hoverable">
          <img class="card-img-top" src="{{ '/assets/img/qfsg_cft_preview.jpg' | relative_url }}" alt="qfsg/cft thumbnail">
          <div class="card-body">
            <h2 class="card-title">qfsg/cft</h2>
          </div>
        </div>
      </a>
    </div>
  </div>
</div>

<div id="notes-gate">
  <p>The rest of this page is password protected.</p>
  <input type="password" id="notes-password" placeholder="Password" autocomplete="off">
  <button type="button" class="btn btn-outline-primary" id="notes-unlock">Unlock</button>
  <p id="notes-error" hidden>Incorrect password.</p>
</div>

<div id="notes-content" hidden>

  <div class="notes-group">
    <h2>f/</h2>
    <ul class="notes-list">
      <li><a href="{{ '/assets/pdf/notes/f/4/a1/t.pdf' | relative_url }}" target="_blank" rel="noopener">4/a1</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/4/t.pdf' | relative_url }}" target="_blank" rel="noopener">4</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/app/ak/t.pdf' | relative_url }}" target="_blank" rel="noopener">app/ak</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/app/ak1/t.pdf' | relative_url }}" target="_blank" rel="noopener">app/ak1</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/app/ak2/t.pdf' | relative_url }}" target="_blank" rel="noopener">app/ak2</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/goal/t.pdf' | relative_url }}" target="_blank" rel="noopener">goal</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/gr/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">gr/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/gr/2/t.pdf' | relative_url }}" target="_blank" rel="noopener">gr/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/gr/2026/t.pdf' | relative_url }}" target="_blank" rel="noopener">gr/2026</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/gr/3/t.pdf' | relative_url }}" target="_blank" rel="noopener">gr/3</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/gr/n/t.pdf' | relative_url }}" target="_blank" rel="noopener">gr/n</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/jua/i/t.pdf' | relative_url }}" target="_blank" rel="noopener">jua/i</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/lie/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">lie/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/lie/2/t.pdf' | relative_url }}" target="_blank" rel="noopener">lie/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/qft/ch1/t.pdf' | relative_url }}" target="_blank" rel="noopener">qft/ch1</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/qft/ch3/t.pdf' | relative_url }}" target="_blank" rel="noopener">qft/ch3</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/qft/pp/t.pdf' | relative_url }}" target="_blank" rel="noopener">qft/pp</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/qft/t.pdf' | relative_url }}" target="_blank" rel="noopener">qft</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/samp/rewrite/t.pdf' | relative_url }}" target="_blank" rel="noopener">samp/rewrite</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/samp/t.pdf' | relative_url }}" target="_blank" rel="noopener">samp</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/sm/summary/t.pdf' | relative_url }}" target="_blank" rel="noopener">sm/summary</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/sm/t.pdf' | relative_url }}" target="_blank" rel="noopener">sm</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/string/t.pdf' | relative_url }}" target="_blank" rel="noopener">string</a></li>
      <li><a href="{{ '/assets/pdf/notes/f/ttt/t.pdf' | relative_url }}" target="_blank" rel="noopener">ttt</a></li>
    </ul>
  </div>
  <div class="notes-group">
    <h2>th/</h2>
    <ul class="notes-list">
      <li><a href="{{ '/assets/pdf/notes/th/app/ht/template.pdf' | relative_url }}" target="_blank" rel="noopener">app/ht</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/1/template.pdf' | relative_url }}" target="_blank" rel="noopener">ced/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/2/2.pdf' | relative_url }}" target="_blank" rel="noopener">ced/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/3/3.pdf' | relative_url }}" target="_blank" rel="noopener">ced/3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/4/4.pdf' | relative_url }}" target="_blank" rel="noopener">ced/4</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/5/5.pdf' | relative_url }}" target="_blank" rel="noopener">ced/5</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/6/6.pdf' | relative_url }}" target="_blank" rel="noopener">ced/6</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/8/8.pdf' | relative_url }}" target="_blank" rel="noopener">ced/8</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/9/9.pdf' | relative_url }}" target="_blank" rel="noopener">ced/9</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/ELECTRO 1_merged_merged.pdf' | relative_url }}" target="_blank" rel="noopener">ced/ELECTRO 1_merged_merged</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/ca1/template.pdf' | relative_url }}" target="_blank" rel="noopener">ced/ca1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/ca2/t.pdf' | relative_url }}" target="_blank" rel="noopener">ced/ca2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/ca3/t.pdf' | relative_url }}" target="_blank" rel="noopener">ced/ca3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/ced/rev/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">ced/rev/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/man/EVINManifolds.pdf' | relative_url }}" target="_blank" rel="noopener">man/EVINManifolds</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/man/THOMASManifolds.pdf' | relative_url }}" target="_blank" rel="noopener">man/THOMASManifolds</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/man/notes/template.pdf' | relative_url }}" target="_blank" rel="noopener">man/notes</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/man/tut/1/template.pdf' | relative_url }}" target="_blank" rel="noopener">man/tut/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/hw/hw1/t.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/hw/hw1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/hw/hw2/t.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/hw/hw2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/1/1.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/10/10.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/10</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/2/2.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/3/3.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/4/4.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/4 (4)</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/4/template.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/4 (template)</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/5/5.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/5</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/6/6.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/6</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/7/7.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/7</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/8/8.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/8</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/9/9.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/9</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/t/t2/template.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/t/t2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/t/t3/t.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/t/t3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/t/t4/t.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/t/t4</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/t1/template.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n/t1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/n/template.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/n</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/pp/2024/t.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/pp/2024</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/qm2/rev/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">qm2/rev/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/1/template.pdf' | relative_url }}" target="_blank" rel="noopener">s2/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/STAT PHYS NOTES COMP.pdf' | relative_url }}" target="_blank" rel="noopener">s2/STAT PHYS NOTES COMP</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/Statistical_Physics_II.pdf' | relative_url }}" target="_blank" rel="noopener">s2/Statistical_Physics_II</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/The Statistical Physics notessss.pdf' | relative_url }}" target="_blank" rel="noopener">s2/The Statistical Physics notessss</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/hw2/template.pdf' | relative_url }}" target="_blank" rel="noopener">s2/hw2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/hw3/template.pdf' | relative_url }}" target="_blank" rel="noopener">s2/hw3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/hw5/t.pdf' | relative_url }}" target="_blank" rel="noopener">s2/hw5</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/1.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n (1)</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/2/2.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/3/3.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n/3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/4/4.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n/4</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/5/5.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n/5</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/6/6.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n/6</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/7/t.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n/7</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/rev/t.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n/rev</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/n/template.pdf' | relative_url }}" target="_blank" rel="noopener">s2/n (template)</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/pp/2023/template.pdf' | relative_url }}" target="_blank" rel="noopener">s2/pp/2023</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/rev/1/pp/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">s2/rev/1/pp/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/rev/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">s2/rev/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/s2/stat phys II ruadhri.pdf' | relative_url }}" target="_blank" rel="noopener">s2/stat phys II ruadhri</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/sent/haskins_paul_HW3.pdf' | relative_url }}" target="_blank" rel="noopener">sent/haskins_paul_HW3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/sent/template.pdf' | relative_url }}" target="_blank" rel="noopener">sent</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/sp1/n/w3/template.pdf' | relative_url }}" target="_blank" rel="noopener">sp1/n/w3</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/srv/psets/hw1/paul_haskins_RAHW1.pdf' | relative_url }}" target="_blank" rel="noopener">srv/psets/hw1/paul_haskins_RAHW1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/srv/psets/hw1/template.pdf' | relative_url }}" target="_blank" rel="noopener">srv/psets/hw1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/srv/psets/hw2/Paul_Haskins_RAHW2.pdf' | relative_url }}" target="_blank" rel="noopener">srv/psets/hw2/Paul_Haskins_RAHW2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/srv/psets/hw2/template.pdf' | relative_url }}" target="_blank" rel="noopener">srv/psets/hw2</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/srv/psets/hw3/RAHW3 Paul Haskins.pdf' | relative_url }}" target="_blank" rel="noopener">srv/psets/hw3/RAHW3 Paul Haskins</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/srv/psets/hw4/template.pdf' | relative_url }}" target="_blank" rel="noopener">srv/psets/hw4</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/thermo/a/2024/template.pdf' | relative_url }}" target="_blank" rel="noopener">thermo/a/2024</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/thermo/a/n/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">thermo/a/n/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/thermo/ca1/template.pdf' | relative_url }}" target="_blank" rel="noopener">thermo/ca1</a></li>
      <li><a href="{{ '/assets/pdf/notes/th/thermo/ca2/sub/template.pdf' | relative_url }}" target="_blank" rel="noopener">thermo/ca2/sub</a></li>
    </ul>
  </div>
  <div class="notes-group">
    <h2>typography/</h2>
    <ul class="notes-list">
      <li><a href="{{ '/assets/pdf/notes/typography/fry1/APS_Physical_Review_Journals_Template/preprint/preprint.pdf' | relative_url }}" target="_blank" rel="noopener">preprint</a></li>
      <li><a href="{{ '/assets/pdf/notes/typography/fry1/APS_Physical_Review_Journals_Template/reprint/apssamp_reprint.pdf' | relative_url }}" target="_blank" rel="noopener">reprint</a></li>
    </ul>
  </div>
  <!-- QFSG_AUTO_START -->
  <div class="notes-group">
    <h2>qfsg/</h2>
    <ul class="notes-list">
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/hw/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft/hw/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/hw/2/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft/hw/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/hw/3/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft/hw/3</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/hw/4/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft/hw/4</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/hw/5/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft/hw/5</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/hw/6/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft/hw/6</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/hw/7/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft/hw/7</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/cft/t.pdf' | relative_url }}" target="_blank" rel="noopener">cft</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/lft/hw/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">lft/hw/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/lft/hw/2/t.pdf' | relative_url }}" target="_blank" rel="noopener">lft/hw/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/hw/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">m/hw/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/hw/2/t.pdf' | relative_url }}" target="_blank" rel="noopener">m/hw/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/hw/3/t.pdf' | relative_url }}" target="_blank" rel="noopener">m/hw/3</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/hw/4/t.pdf' | relative_url }}" target="_blank" rel="noopener">m/hw/4</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/hw/5/t.pdf' | relative_url }}" target="_blank" rel="noopener">m/hw/5</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/t.pdf' | relative_url }}" target="_blank" rel="noopener">m</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/tut/1/t.pdf' | relative_url }}" target="_blank" rel="noopener">m/tut/1</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/m/tut/2/t.pdf' | relative_url }}" target="_blank" rel="noopener">m/tut/2</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/reading/AMPP/t.pdf' | relative_url }}" target="_blank" rel="noopener">reading/AMPP</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/reading/bundles/t.pdf' | relative_url }}" target="_blank" rel="noopener">reading/bundles</a></li>
      <li><a href="{{ '/assets/pdf/notes/qfsg/reading/t.pdf' | relative_url }}" target="_blank" rel="noopener">reading</a></li>
    </ul>
  </div>
  <!-- QFSG_AUTO_END -->

</div>

<script>
  (function () {
    var PASSWORD_HASH = "28f99741ddaa2ebb553733be2012124cdace884ea36eed96d29d8ae36e1b2206";
    var gate = document.getElementById("notes-gate");
    var content = document.getElementById("notes-content");
    var input = document.getElementById("notes-password");
    var button = document.getElementById("notes-unlock");
    var error = document.getElementById("notes-error");

    function sha256Hex(text) {
      var data = new TextEncoder().encode(text);
      return crypto.subtle.digest("SHA-256", data).then(function (buf) {
        return Array.from(new Uint8Array(buf))
          .map(function (b) { return b.toString(16).padStart(2, "0"); })
          .join("");
      });
    }

    function reveal() {
      gate.hidden = true;
      content.hidden = false;
    }

    function unlock() {
      sha256Hex(input.value).then(function (hash) {
        if (hash === PASSWORD_HASH) {
          try { sessionStorage.setItem("notes-unlocked", "1"); } catch (e) {}
          reveal();
        } else {
          error.hidden = false;
        }
      });
    }

    button.addEventListener("click", unlock);
    input.addEventListener("keydown", function (e) {
      if (e.key === "Enter") unlock();
    });

    try {
      if (sessionStorage.getItem("notes-unlocked") === "1") {
        reveal();
      }
    } catch (e) {}
  })();
</script>
