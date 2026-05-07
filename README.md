export default function KeyLeasePrototype() {
  const properties = [
    {
      id: 1,
      title: "Modern Studio Apartment",
      location: "Shah Alam, Selangor",
      price: "RM 1,200/month",
      size: "450 sqft",
      image:
        "https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?q=80&w=1200&auto=format&fit=crop",
    },
    {
      id: 2,
      title: "Minimalist Condo",
      location: "Subang Jaya, Selangor",
      price: "RM 1,850/month",
      size: "720 sqft",
      image:
        "https://images.unsplash.com/photo-1494526585095-c41746248156?q=80&w=1200&auto=format&fit=crop",
    },
  ];

  return (
    <div className="min-h-screen bg-[#F6F4FF] text-gray-800 flex justify-center p-6">
      <div className="w-full max-w-sm bg-white rounded-[32px] shadow-2xl overflow-hidden border border-purple-100">
        {/* Header */}
        <div className="bg-gradient-to-br from-purple-700 to-violet-500 p-6 text-white">
          <div className="flex items-center justify-between">
            <div>
              <h1 className="text-3xl font-bold tracking-tight">KeyLease</h1>
              <p className="text-sm opacity-90">Rent With Ease</p>
            </div>

            <div className="w-14 h-14 rounded-2xl bg-white/20 backdrop-blur flex items-center justify-center text-2xl font-bold border border-white/20">
              K
            </div>
          </div>

          <div className="mt-5 bg-white rounded-2xl px-4 py-3 text-gray-500 text-sm shadow-md">
            🔍 Search rental properties...
          </div>
        </div>

        {/* Featured Properties */}
        <div className="p-5 space-y-5">
          <div className="flex items-center justify-between">
            <h2 className="font-semibold text-lg">Featured Properties</h2>
            <button className="text-sm text-purple-700 font-medium">
              View All
            </button>
          </div>

          {properties.map((property) => (
            <div
              key={property.id}
              className="bg-white rounded-3xl overflow-hidden shadow-lg border border-purple-100"
            >
              <img
                src={property.image}
                alt={property.title}
                className="w-full h-44 object-cover"
              />

              <div className="p-4 space-y-2">
                <div className="flex justify-between items-start gap-3">
                  <div>
                    <h3 className="font-semibold text-lg leading-tight">
                      {property.title}
                    </h3>
                    <p className="text-sm text-gray-500">
                      📍 {property.location}
                    </p>
                  </div>

                  <div className="bg-purple-100 text-purple-700 text-xs px-3 py-1 rounded-full font-medium whitespace-nowrap">
                    {property.size}
                  </div>
                </div>

                <div className="flex items-center justify-between pt-2">
                  <p className="font-bold text-purple-700 text-lg">
                    {property.price}
                  </p>

                  <button className="bg-purple-700 hover:bg-purple-800 transition text-white px-4 py-2 rounded-xl text-sm font-medium">
                    Rent Now
                  </button>
                </div>

                <div className="grid grid-cols-2 gap-3 pt-3">
                  <button className="bg-[#F6F4FF] text-purple-700 py-3 rounded-2xl text-sm font-medium border border-purple-100 hover:bg-purple-100 transition">
                    🎥 Virtual Tour
                  </button>

                  <button className="bg-[#F6F4FF] text-purple-700 py-3 rounded-2xl text-sm font-medium border border-purple-100 hover:bg-purple-100 transition">
                    📄 E-Contract
                  </button>
                </div>
              </div>
            </div>
          ))}

          {/* Smart Lock Section */}
          <div className="bg-gradient-to-br from-purple-700 to-violet-500 rounded-3xl p-5 text-white shadow-lg">
            <div className="flex items-center justify-between">
              <div>
                <p className="text-sm opacity-80">Smart Lock Access</p>
                <h3 className="text-xl font-semibold mt-1">
                  Digital Key Enabled
                </h3>
              </div>

              <div className="w-14 h-14 bg-white/20 rounded-2xl flex items-center justify-center text-2xl">
                🔐
              </div>
            </div>

            <div className="mt-5 bg-white/10 rounded-2xl p-4 border border-white/10">
              <p className="text-sm opacity-90">
                Verified access with Face ID & PIN security.
              </p>

              <button className="mt-4 w-full bg-white text-purple-700 py-3 rounded-2xl font-semibold hover:bg-purple-100 transition">
                Unlock Door
              </button>
            </div>
          </div>

          {/* Payment Card */}
          <div className="bg-white border border-purple-100 rounded-3xl p-5 shadow-lg">
            <div className="flex justify-between items-center">
              <div>
                <p className="text-gray-500 text-sm">Monthly Rental</p>
                <h3 className="text-2xl font-bold text-purple-700">
                  RM 1,200
                </h3>
              </div>

              <div className="bg-[#F6F4FF] px-4 py-2 rounded-2xl text-sm text-purple-700 font-medium">
                FPX Ready
              </div>
            </div>

            <button className="mt-5 w-full bg-purple-700 hover:bg-purple-800 transition text-white py-3 rounded-2xl font-semibold">
              Proceed Payment
            </button>
          </div>
        </div>

        {/* Bottom Navigation */}
        <div className="bg-purple-700 text-white grid grid-cols-4 py-4 rounded-t-[28px]">
          <button className="flex flex-col items-center text-sm gap-1 opacity-100">
            🏠
            <span>Home</span>
          </button>

          <button className="flex flex-col items-center text-sm gap-1 opacity-80">
            🔍
            <span>Browse</span>
          </button>

          <button className="flex flex-col items-center text-sm gap-1 opacity-80">
            ❤️
            <span>Saved</span>
          </button>

          <button className="flex flex-col items-center text-sm gap-1 opacity-80">
            👤
            <span>Account</span>
          </button>
        </div>
      </div>
    </div>
  );
}
