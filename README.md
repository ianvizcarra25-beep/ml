import { useState } from "react";
import Header from "../components/Header";
import Hero from "../components/Hero";
import About from "../components/About";
import Menu from "../components/Menu";
import Reviews from "../components/Reviews";
import Gallery from "../components/Gallery";
import Location from "../components/Location";
import Contact from "../components/Contact";
import Footer from "../components/Footer";
import ReservationDrawer from "../components/ReservationDrawer";

export default function Home() {
  const [reserveOpen, setReserveOpen] = useState(false);

  return (
    <div>
      <Header onReserveClick={() => setReserveOpen(true)} />
      <Hero onReserveClick={() => setReserveOpen(true)} />
      <About />
      <Menu />
      <Reviews />
      <Gallery />
      <Location />
      <Contact />
      <Footer />
      <ReservationDrawer
        open={reserveOpen}
        onClose={() => setReserveOpen(false)}
      />
    </div>
  );
}
