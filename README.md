Dnevni pregled obavjestenja sa e-Nabavke BiH (open.ejn.gov.ba) po kljucnim rijecima.

Koristi samo standardnu biblioteku (nije potreban pip install).

Prvo pokretanje:   python nabavke.py --discover
Redovno pokretanje: python nabavke.py
"""
import json
import os
import re
import smtplib
import sys
import urllib.request
import xml.etree.ElementTree as ET
from datetime import date
from email.message import EmailMessage
from pathlib import Path

# ----------------------------- POSTAVKE ------------------------------
BASE = "https://open.ejn.gov.ba"
ENTITY_SET = "AnnouncementProcedureNotices"  # obavjestenja o nabavci (provjeri sa --discover)
# Regex-i; \bstolic hvata: stolica, stolice, stolicama, stolicu...
KEYWORDS = [r"\bstolic"]
MAX_RECORDS = 500  # koliko najnovijih zapisa pregledati pri svakom pokretanju
# ---------------------------------------------------------------------

HERE = Path(__file__).resolve().parent
SEEN_FILE = HERE / "vidjeno.json"
OUT_DIR = HERE / "rezultati"
GUID = re.compile(r"^[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}$")


def http_get(url):
    req = urllib.request.Request(url, headers={"Accept": "application/json, application/xml"})
    with urllib.request.urlopen(req, timeout=90) as r:
        return r.read()


def entity_properties(entity_set):
    """Cita $metadata i vraca listu naziva polja za dati entity set."""
    root = ET.fromstring(http_get(f"{BASE}/$metadata"))
    type_name = None
    for el in root.iter():
        if el.tag.endswith("EntitySet") and el.get("Name") == entity_set:
            type_name = el.get("EntityType").split(".")[-1]
    if not type_name:
        names = sorted(el.get("Name") for el in root.iter() if el.tag.endswith("EntitySet"))
        sys.exit(f"Entity set '{entity_set}' ne postoji. Dostupni:\n" + "\n".join(names))
    for el in root.iter():
        if el.tag.endswith("EntityType") and el.get("Name") == type_name:
            return [p.get("Name") for p in el if p.tag.endswith("Property")]
    return []


def pick(props, hints):
    for h in hints:
        for p in props:
            if h.lower() in p.lower():
                return p
    return None


def fetch_recent(props):
    date_field = pick(props, ["PublicationDate", "PublishDate", "Published", "SentDate", "CreatedDate", "Date"])
    url = f"{BASE}/{ENTITY_SET}?$top=100"
    if date_field:
        url += f"&$orderby={date_field} desc"
    records = []
    while url and len(records) < MAX_RECORDS:
        data = json.loads(http_get(url))
        records.extend(data.get("value", []))
        url = data.get("@odata.nextLink")
    return records[:MAX_RECORDS]


def record_id(rec, props):
    f = "Id" if "Id" in props else pick(props, ["Id"])
    return str(rec.get(f)) if f else json.dumps(rec, sort_keys=True)[:200]


def describe(rec, rid):
    lines = []
    for k, v in rec.items():
        if isinstance(v, (str, int, float)) and str(v).strip():
            lines.append(f"  {k}: {str(v)[:160]}")
    if GUID.match(rid):
        lines.append(f"  Mogući PDF (provjeri): https://docs.ejn.gov.ba/Procurement/{rid}.pdf")
    return "\n".join(lines)


def send_email(subject, body):
    host = os.environ.get("SMTP_HOST")
    if not host:
        return
    msg = EmailMessage()
    msg["Subject"], msg["From"], msg["To"] = subject, os.environ["SMTP_USER"], os.environ["MAIL_TO"]
    msg.set_content(body)
    with smtplib.SMTP_SSL(host, int(os.environ.get("SMTP_PORT", "465"))) as s:
        s.login(os.environ["SMTP_USER"], os.environ["SMTP_PASS"])
        s.send_message(msg)


def main():
    props = entity_properties(ENTITY_SET)

    if "--discover" in sys.argv:
        print("Polja:", ", ".join(props))
        recs = fetch_recent(props)
        print(f"\nDohvaćeno zapisa: {len(recs)}")
        if recs:
            print("\nPrimjer zapisa:\n" + json.dumps(recs[0], ensure_ascii=False, indent=2)[:3000])
        return

    seen = set(json.loads(SEEN_FILE.read_text("utf-8"))) if SEEN_FILE.exists() else set()
    patterns = [re.compile(k, re.IGNORECASE) for k in KEYWORDS]
    found = []
    for rec in fetch_recent(props):
        rid = record_id(rec, props)
        if rid in seen:
            continue
        text = json.dumps(rec, ensure_ascii=False)
        if any(p.search(text) for p in patterns):
            found.append((rid, rec))
        seen.add(rid)

    SEEN_FILE.write_text(json.dumps(sorted(seen)), "utf-8")
    OUT_DIR.mkdir(exist_ok=True)
    body = f"Nova obavještenja ({date.today()}): {len(found)}\n\n"
    body += "\n\n".join(f"#{i}\n{describe(r, rid)}" for i, (rid, r) in enumerate(found, 1))
    (OUT_DIR / f"{date.today()}.txt").write_text(body, "utf-8")
    print(body)
    if found:
        send_email(f"Javne nabavke: {len(found)} novih (stolice)", body)


if __name__ == "__main__":
    main()
