import React, { useEffect, useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { motion } from "framer-motion";

export default function CurrencyRates() { const [rates, setRates] = useState(null); const [loading, setLoading] = useState(true);

const currencies = ["MMK", "PHP", "INR", "NPR", "JPY", "SGD"];

useEffect(() => { const fetchRates = async () => { try { // Using exchangerate.host API (free & no key required) const res = await fetch( "https://api.exchangerate.host/latest?base=AUD" ); const data = await res.json(); setRates(data.rates); setLoading(false); } catch (error) { console.error("Error fetching rates:", error); setLoading(false); } };

fetchRates();
const interval = setInterval(fetchRates, 60000); // update every 1 min
return () => clearInterval(interval);

}, []);

if (loading) { return <div className="p-6 text-center text-lg">Loading currency rates...</div>; }

return ( <div className="min-h-screen flex flex-col items-center justify-center bg-gray-100 p-6"> <motion.h1 className="text-3xl font-bold mb-6" initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} > Currency Rates to AUD </motion.h1> <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4"> {currencies.map((cur) => ( <motion.div key={cur} initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.3 }} > <Card className="rounded-2xl shadow-lg bg-white"> <CardContent className="p-6 text-center"> <p className="text-xl font-semibold">{cur}</p> <p className="text-2xl mt-2"> {rates && rates[cur] ? rates[cur].toFixed(2) : "-"} </p> </CardContent> </Card> </motion.div> ))} </div> </div> ); }

